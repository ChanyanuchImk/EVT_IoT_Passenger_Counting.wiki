## **ชื่อโปรเจค EVT IoT Passenger Counting**

### **รายชื่อสมาชิก**

ชัญญานุช อิ่มเกิด 6609650277 (ChanyanuchImk)

ดวงกมล แก้วสาลาภูมิ 6609650384 (Duangkamolka0) ทำในรายวิชา CS361 เท่านั้น

พีรดา งามวงศ์วิโรจน์ 6609650533 (Gracegarlet) ทำในรายวิชา CS361 เท่านั้น

ภคิน มณีรัตน์ 6609650558 (pakinz007x)


สิฏฐิยา สง่าเมือง 6609650681 (ssomry)

อนุตตมา แสงทอง 6609650731 (anuttamii) ทำในรายวิชา CS361 เท่านั้น

### **การออกแบบและสร้าง Workflow**

ในส่วนของขั้นตอนการ Analysis ข้อมูล Dataset ที่ได้มานั้น ได้ออกแบบโดยเริ่มตั้งแต่การ Ingest Dataset มาใส่ไว้ใน S3 Bucket ผ่านการใช้ Lambda Function และเมื่อมีข้อมูลเข้ามาใน S3 Bucket จะไป Trigger ตัว Lambda Function ให้ทำงานในส่วนของการ Transform ต่อ หลังจากทำการ Transform และ Validate แล้ว จึงนำ Dataset ที่ถูก Transform แล้วมาเก็บไว้ใน S3 Bucket เพื่อนำไปทำงานในขั้นตอน Analysis ต่อ โดยวิเคราะห์ข้อมูลตัว Dataset ที่ทำการ Cleaning ในขั้นตอน Transform แล้ว โดยใช้ SageMaker Notebook เพื่อวิเคราะห์ข้อมูล จากนั้นจะทำการดึง Dataset ที่อยู่ใน S3 Bucket ผ่านการเรียกใช้ API เพื่อนำเข้ามาใช้ใน Train Model ภายใน Google Colab Notebook โดยจะ Train จาก Base ที่เป็น Pre-Trained Model Yolov8n และเมื่อทำการ Train เสร็จสิ้นตามจำนวนชุดข้อมูลและจำนวนรอบที่ต้องการแล้ว จึงนำมาตรวจสอบผลการ Evaluate จากตัว Model และเมื่อได้ค่า Precision Recall และmAP เป็นที่น่าพึงพอใจแล้ว ก็ทำการนำเอาตัว Model นั้น ขึ้นไปเก็บบน S3 Bucket ซึ่งเหตุผลที่ออกแบบ Workflow นี้ เนื่องจากเหตุผลทางข้อจำกัด ที่ต้องออกแบบ Workflow ให้เข้ากับทรัพยากรที่มีอยู่ ดังนั้นจึงเลือกนำเอา Google Colab Notebook มาใช้เพื่อ Train Model เนื่องจากต้องใช้ทรัพยากรที่ค่อนข้างมาก

### **ผลการ Evaluate**
เมื่อนำ Dataset มา Train Model ตามที่กำหนดไว้แล้ว เมื่อ Train Model เสร็จ จึงนำประเมินประสิทธิภาพของ Model ที่ Train มา ด้วย Test Set จากผลการประเมิน Model ที่ใช้ Pre-Trained Model และ Fine-Tuned ด้วย Dataset จำนวน 2 datasets จาก Roboflow และแบ่งจำนวนชุด Train Test และ Valid เป็น 70% 15% และ15% ตามลำดับ ได้ผลการประเมินประสิทธิภาพของตัว Model ได้ ดังนี้ ตัว Model มีค่า Precision อยู่ที่ 0.955 Recall อยู่ที่ 0.921 mAP50-95 อยู่ที่ 0.684 mAP50 อยู่ที่ 0.972 และmAP75 อยู่ที่ 0.831 ดังรูป 

<img width="661" height="440" alt="image" src="https://github.com/user-attachments/assets/6394ad74-7333-45ee-ba2a-58cde986e858" />

### **Challenges and Solutions**

ปัญหาที่พบในระหว่างการทำงาน คือ บัญชี AWS ถูกยกเลิก (Deactivate) โดยไม่ทราบสาเหตุที่ชัดเจนทำให้เกิดการสูญเสียข้อมูลและจำเป็นต้องสร้างบริการ AWS ใหม่ทั้งหมด ทำให้เกิดการล่าช้าอย่างมากในการดำเนินงาน และยังมี service ที่คิดค่าบริการที่สูง ทำให้ค่าบริการอาจเกินกำหนด เช่น sagemaker จึงเลือกเปลี่ยนไปใช้ google colab แทน อีกทั้งยังมีปัญหาการตัดการเชื่อมต่อหรือ session หมดอายุ ของ google colab  ที่เกิดขึ้นระหว่างการ train model ที่ใช้ระยะเวลานาน จึงเลือกใช้ gpu เป็น runtime
