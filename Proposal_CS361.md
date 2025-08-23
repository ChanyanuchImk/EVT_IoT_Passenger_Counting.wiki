<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ชื่อโปรเจค : EVT IoT Passenger Counting</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Problem Statement:<span class="Apple-converted-space">&nbsp;</span></b><b></b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ปัญหาและความต้องการ<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">1) ต้องการแก้ไขปัญหาความแออัดบนรถโดยสารสาธารณะ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">2) ต้องการให้ผู้ประกอบการสามารถวางแผนเวลาเดินรถได้อย่างมีประสิทธิภาพ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ผู้ใช้และผู้มีส่วนเกี่ยวข้อง ได้แก่ พนักงานขับรถโดยสารภายในศูนย์ราชการแจ้งวัฒนะ บริษัทรถโดยสารที่ให้บริการในศูนย์ราชการแจ้งวัฒนะ ผู้โดยสารรถโดยสารภายในศูนย์ราชการ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Objectives: ฟังก์ชันในกลุ่มพนักงานขับรถและบริษัทรถโดยสารที่ให้บริการภายในศูนย์ราชการแจ้งวัฒนะมีดังนี้<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">1) ฟังก์ชันตรวจจับผู้โดยสารบนรถโดยสารสาธารณะ และแสดงผลจำนวนผู้โดยสารบนรถโดยสาร ณ ขณะนั้น<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">2) ฟังก์ชันการแสดงจำนวนผู้โดยสารสูงสุดภายในวันนั้น<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">3) ฟังก์ชันการแสดงจำนวนผู้โดยสารทั้งหมดภายในวันนั้น<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">4) ฟังก์ชันการส่งการแจ้งเตือนไปยังผู้ดูแลเมื่อมีผู้โดยสารมากเกินกำหนด เพื่อให้ผู้ดูแลสามารถจัดการปริมาณรถให้เหมาะสมกับจำนวนผู้โดยสาร ณ ขณะนั้น</p>

  |  
-- | --
  |  


<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><br>
<b>Initial Architecture:<span class="Apple-converted-space">&nbsp;</span></b><b></b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>&nbsp;</b><b></b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Assumption &amp; Constraints:<span class="Apple-converted-space">&nbsp;</span></b><b></b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Technical Constraints<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">1) ต้องพัฒนาเป็น Web Application เพื่อแสดง Dashboard<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">2) พัฒนาและปรับปรุง Model ด้วยภาษา Python และเก็บข้อมูลบนฐานข้อมูลประเภท Relational Database</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Project Constraints<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">1) ระยะเวลาในการพัฒนาซอฟต์แวร์ที่พร้อมใช้งาน คือ 13 สัปดาห์ และต้องส่งมอบภายในวันที่ 21 พฤศจิกายน 2568</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">2) &nbsp;จัดทำเป็น 2 Sprints โดย Sprint 1 เสร็จภายในวันที่ 19 กันยายน 2568 Sprint 2 เสร็จภายในวันที่ 24 ตุลาคม 2568</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><img src="blob:https://github.com/ce9b94ff-9aaa-47a3-a9d2-999b18bdb52b" alt="ไม่ทราบ.png"></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><br>
Well-Architecture Diagram:</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Operational Excellence<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง - มี Service ที่ Managed ช่วยลดภาระในการดูแลเซิร์ฟเวอร์ ดูแลและปรับปรุงง่าย</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน - อาจจะต้องเพิ่มบริการเพื่อ Monitoring เช่น CloudWatch</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Security</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง - มีการคุมสิทธิ์ได้แบบละเอียด มีระบบยืนยันตัวตนเพื่อความปลอดภัย</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน - ต้องมีการจัดการ secret/certification ของตัว IoT Device เพื่อความเสี่ยง</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Reliability</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง – DynamoDB มีการรองรับ multi-AZ replication โดยอัตโนมัติ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน – Lambda มี Cold start latency ทำให้เกิดการหน่วงต่อการประมวลผลแบบ Realtime</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Performance Efficiency</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง – DynamoDB มี Auto-Scaling ทั้งให้การทำงานมีความยืดหยุ่น</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน – อาจเกิด Bottleneck ซึ่งจะทำให้ latency สูงขึ้น เนื่องจากมีการเชื่อมต่อกับหลาย Services</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Cost Optimization</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง - เป็น Services ที่ Pay-per-Use คือการจ่ายตามการใช้งานจริง ใช้เท่านั้นจ่ายเท่านั้น</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน – ถ้ามีการส่งข้อมูลมากหรือมีผู้ใช้งานปริมาณมาก อาจจะทำให้ค่า IoT Core และ AppSync subscription มีค่าใช้จ่ายสูงตาม</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ด้าน Sustainability</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดแข็ง - ใช้ Serverless ซึ่งสามารถช่วยลด Carbon Footprint ได้ และมีการใช้พลังงานเฉพาะเมื่อมีการใช้งาน</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">จุดอ่อน - ถ้าออกแบบ Query ใน DynamoDB และ GraphQL ไม่ดี อาจจะทำให้ใช้ทรัพยากรเกินความจำเป็น</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Development/Improvement Plan:<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">แผนในการพัฒนา<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ก่อนถึงกำหนด Checkpoint#1 :<span class="Apple-converted-space">&nbsp;</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- เริ่มทำการเก็บ Dataset จริง</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- สร้าง Prototype ของหน้า Dashboard</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- ศึกษา Models ที่จะนำมาใช้ใน Project</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- ศึกษา AWS Services ที่จะนำมาใช้ใน Project และวางแผน AWS Architecture Diagram ให้เป็นไปตามหลัก Well Architecture Framework</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- ศึกษาการใช้งานกล้อง IoT</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- Train Model เบื้องต้น</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ก่อนถึงกำหนด Checkpoint#2 :</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- พัฒนา Dashboard ตาม Prototype ที่ได้วางไว้</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- เชื่อมตัว IoT และ Dashboard ให้สามารถใช้งานบน AWS Services ได้ และตรงตามหลัก Well Architecture Framework</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- นำกล้อง IoT ไปทดลองประสิทธิภาพของ Model Detecting</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">- นำ Model ที่ทำการทดลองแล้ว มาปรับปรุงประสิทธิภาพ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ก่อนถึงกำหนด Final</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - นำ Model ที่ปรับปรุงประสิทธิภาพแล้ว ไปทดสอบอีกครั้ง</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - ทดสอบการทำงานของทุกส่วนของ AWS Services ที่จะนำไปใช้งาน</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - ทำข้อมูลผลทดสอบการนำไปใช้งานจริง และเตรียมข้อมูลเพื่อนำเสนอ</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Success Criteria: &nbsp;</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Product ที่ได้จากการทำ Project จะต้องสามารถนำไปติดตั้งบนรถโดยสารสาธารณะ และสามารถทำงาน Detecting จำนวนคนบนรถได้อย่างแม่นยำ โดยไม่มีข้อผิดพลาด และใช้งานได้จริง สามารถให้ข้อมูลบน Dashboard ได้ตามจริง และเก็บผลสถิติข้อมูลจำนวนผู้โดยสารรายวันลงบนฐานข้อมูล และสามารถแจ้งเตือนไปถึงผู้ดูแลเมื่อมีผู้โดยสารมากเกินกำหนด เพื่อให้ผู้ดูแลสามารถจัดการปริมาณรถให้เหมาะสมกับจำนวนผู้โดยสาร ณ ขณะนั้น</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">&nbsp;</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ราชื่อสมาชิก</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ชัญญานุช อิ่มเกิด 6609650277 (ChanyanuchImk)</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ดวงกมล แก้วสาลาภูมิ 6609650384 (Duangkamolka0)</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">พีรดา งามวงศ์วิโรจน์ 6609650533 (Gracegarlet)</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">ภคิน มณีรัตน์ 6609650558&nbsp; (pakinz007x)</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">สิฏฐิยา สง่าเมือง 6609650681 (ssomry)</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 13.0px '.ThonburiUI'">อนุตตมา</span> <span style="font: 13.0px '.ThonburiUI'">แสงทอง</span> 6609650731 (anuttamii)</p>
<br class="Apple-interchange-newline">