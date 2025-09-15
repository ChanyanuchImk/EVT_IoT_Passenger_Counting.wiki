## **ชื่อโปรเจค EVT IoT Passenger Counting**
### **การออกแบบและสร้าง Workflow:**
ในส่วนของการนำเอา Dataset จาก Roboflow มาใช้นั้น จะเริ่มการ Ingestion ข้อมูล Dataset โดยใช้ Lambda Function ในการ Import ตัว Dataset ผ่าน API ของ Roboflow เข้ามา เป็น Format สำหรับการ Train YOLO จากนั้นนำมาแตกไฟล์เก็บไว้ใน temp เป็น chunk จากนั้นส่งต่อไปจัดเก็บไว้ในส่วนของ Bucket S3 ที่สร้างไว้เพื่อเก็บตัว Dataset ซึ่งภายในนั้นจะแบ่งเป็นโฟลเดอร์ที่จัดเก็บข้อมูลสำหรับ Train Test และ Valid รวมถึง Labels ของแต่ละรูปด้วย 
เหตุผลที่ออกแบบ Workflow แบบนี้ เพราะมีความเบา ยืดหยุ่น ราคาไม่แพง รวมถึงสามารถนำไปต่อยอดได้ง่าย แบ่งสัดส่วนการทำ Data Engineering Lifecycle อย่างชัดเจน มองภาพรวมได้ง่าย
ในการนำเอา Dataset จากการเก็บรูปภาพจริงด้วยกล้อง Raspberry Pi มาใช้ จะเริ่มจากการตั้งค่า Pi ให้ทำการ snapshot เมื่อ detect เจอคน จากนั้นเมื่อ snapshot ครบ 50 รูป จากนั้น Pi จะส่ง http post ไปยัง lambda เพื่อรับรูปภาพและอัปโหลดไปสู่ Bucket S3 ที่สร้างไว้เพื่อเก็บ Dataset สำหรับนำไปเทรนโมเดลต่อ
สาเหตุที่ออกแบบ workflow นี้เพราะแต่ละส่วนทำงานเฉพาะด้าน ง่ายต่อการปรับปรุง และ Lambda รองรับการรับหลายไฟล์พร้อมกัน ลดจำนวน http request จึงทำให้ลด latency
### **ผลการทำ EDA ในเบื้องต้น:**
	พบว่าข้อมูลที่นำเอามาจาก Dataset ใน Roboflow นั้นทำการ Cleaning มาแล้ว เมื่อทำ EDA โดยทำผ่าน Jupyter Notebook ใน SageMaker พบว่าไม่มีรูปไหนที่ไม่มี Bounding box หรือไม่มีคนในรูปเลย และมีคนในรูปเฉลี่ยอยู่ที่รูปละ 11.72 คน ซึ่งในที่นี้เป็น Class[0] หมดเลย หมายความว่าทั้งหมดนี้เป็นคนหมดเลย ไม่มี Bounding Box ไป Detect Object เลย ซึ่งใน Set ของส่วน Train มี dataset จำนวน 1000 รูป ภายในรูปทั้งหมด จะมีคนจำนวน 16-17 คนต่อรูปเป็นส่วนใหญ่

<img width="634" height="463" alt="image" src="https://github.com/user-attachments/assets/3e1e56b1-1030-4d05-a44b-1b7d6d441b01" />


