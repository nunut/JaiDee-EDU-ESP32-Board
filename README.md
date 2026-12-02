# JaiDee-EDU-ESP32-Board

**EDU Board V1.0 --- STEM Education, Electronics, IoT & Robotics
Learning Platform**

บอร์ดทดลองและพัฒนาต้นแบบที่ใช้ ESP32 เป็นหน่วยประมวลผล
ออกแบบเพื่อสนับสนุนการเรียนรู้ด้านอิเล็กทรอนิกส์ ระบบสมองกลฝังตัว (Embedded Systems),
IoT, Robotics และการสร้างโครงงาน (Project) โดยรวมวงจรพื้นฐานสำหรับรับสัญญาณ
ขับโหลด ควบคุมมอเตอร์ และจัดการพลังงานไว้บนบอร์ดเดียว
โครงการนี้เกิดจากมีนักศึกษามาทำบอร์ดเยอะมาก บางคน ให้ความเห็นว่าแพงไป สำหรับ design pcb ทางผมจึงมี idea ทำบอร์ด
base line ที่ เป็นพื้นฐานที่บอร์ดต้องมี และใช้เกือบทุกโครงการ และแบ่งพื่นที่ไว้ทำ customize board ที่ออกแบบตามความต้องการ
ได้อีกชั้นหนึ่ง ซึ่งจะทำให้ราคาลดลงไปได้มาก เนื่องจากพื้นฐานได้มีการวางไว้แล้ว

> **สถานะเอกสาร:** Initial project documentation\
> **Hardware version:** EDU Board V1.0\
> **Project repository:** `JaiDee-EDU-ESP32-Board`

------------------------------------------------------------------------
<p align="center">
  <img src="images/3da50f01-0c88-40e5-9ede-002d4067cd86.png" width="45%">
  <img src="EDU Board V1.0 STEM Learning Poster.png" width="45%">
</p>

## ✨ จุดเด่นของโครงการ

-   🧠 **ESP32-based Platform** --- ใช้ ESP32
    เป็นแพลตฟอร์มหลักสำหรับพัฒนาโปรแกรม
-   🔌 **USB Type-C Auto Program** ---
    เชื่อมต่อคอมพิวเตอร์เพื่ออัปโหลดโปรแกรมผ่าน USB Type-C พร้อมระบบ Auto Program
-   ⚡ **Power Section** --- มีภาคจ่ายไฟและส่วนเชื่อมต่อแหล่งพลังงาน
-   📥 **Analog Interface x4** --- อินพุตอนาล็อก 2 ช่อง พร้อมวงจร Buffer และ 2 ช่อง สำหรับมี  Gain 10 100 เลือกได้
-   🔢 **Digital I/O** --- Digital Input 4 ช่อง และ Digital Output 4 ช่อง
-   🔄 **DC Motor Driver x 2** --- ควบคุมมอเตอร์ DC ได้ 2 ช่อง รองรับ
    Forward/Backward
-   🤖 **Servo Interface x4** --- รองรับ Servo Motor 4 ช่อง พร้อมสัญญาณ PWM
    5V
-   🛠️ **Customize PCB** --- สามารถใช้เป็นพื้นฐานในการออกแบบและปรับแต่ง PCB
    ให้เหมาะกับโครงงาน

## 🧩 Hardware Features

  ---------------------------------------------------------------------------------------
  ส่วนการทำงาน                                  จำนวน รายละเอียด
  --------------------- ---------------------------- ------------------------------------
  Main Controller                                  1 ESP32

  Analog Input                                 2 ช่อง Buffer ช่วงสัญญาณ 0--3.29V

  Analog Gain                                    --- Gain 10 / 100 ตามข้อมูลการออกแบบ

  Digital Input                                4 ช่อง อินพุตดิจิทัล

  Digital Output                               4 ช่อง Output 5V ผ่านวงจรขับ Transistor แบบ
                                                     NPN

  DC Motor Driver                              2 ช่อง ควบคุม Forward / Backward

  DC Motor Current                               --- ปรับได้ประมาณ 1--2A ตามข้อมูลการออกแบบ

  Servo Motor                                  4 ช่อง PWM Servo 5V

  Programming Interface                            1 USB Type-C พร้อม Auto Program

  Power Input                                    --- DC Adapter 12V / DC Input 12V

  Battery                                        --- มีการระบุแบตเตอรี่ 3
                                                     เซลล์ในแนวคิดการออกแบบ ---
                                                     รายละเอียดชนิดเซลล์และการต่อวงจรรอยืนยัน
  ---------------------------------------------------------------------------------------

### Analog Input

-   Analog Input จำนวน 4 ช่อง
-   วงจร Buffer รองรับช่วงสัญญาณที่ระบุไว้ 0--3.29V
-   มีตัวเลือก Gain 10 และ 100
-   ช่วงสัญญาณ/ความไวที่ระบุในข้อมูลเบื้องต้น: 1mV--3.3V

**หมายเหตุ:** โปรดตรวจสอบช่วงแรงดันจริง, ค่า Gain, ความละเอียด, Input
impedance และข้อจำกัดของวงจรจาก Schematic ก่อนนำไปใช้งานจริง

### Digital I/O

-   Digital Input จำนวน 4 ช่อง
-   Digital Output จำนวน 4 ช่อง
-   Output ใช้วงจรขับ Transistor แบบ NPN
-   ระบุระดับ Output 5V ในข้อมูลการออกแบบ

**หมายเหตุ:** ระดับแรงดันและกระแสที่ขา Output เป็นคุณสมบัติของวงจรขับ ไม่ควรสรุปว่า
GPIO ของ ESP32 เป็นสัญญาณ 5V-tolerant โปรดตรวจสอบ Schematic
และข้อกำหนดของอุปกรณ์ก่อนต่อใช้งาน

### DC Motor Driver

-   รองรับ DC Motor จำนวน 2 ช่อง
-   ควบคุมทิศทาง Forward / Backward
-   มีการระบุช่วงปรับกระแส 1--2A

**ข้อควรระวัง:** กระแสใช้งานต่อเนื่องและกระแสเริ่มหมุนขึ้นอยู่กับวงจรขับ, อุปกรณ์กำลัง,
PCB trace, ระบบระบายความร้อน และแหล่งจ่ายไฟ
ควรตรวจสอบผลทดสอบและข้อกำหนดจริงก่อนใช้งานกับมอเตอร์

### Servo Motor

-   รองรับ Servo Motor จำนวน 4 ช่อง
-   สัญญาณควบคุม PWM
-   ระบุแรงดันส่วน Servo 5V

ควรใช้แหล่งจ่ายไฟที่รองรับกระแสรวมของ Servo และต่อ GND ร่วมกันตามข้อกำหนดของวงจร

### Power & Programming

-   มีสวิตช์เปิด/ปิดระบบตามการออกแบบ
-   รองรับ DC Adapter 12V และ DC Input 12V
-   มีการระบุแบตเตอรี่ 3 เซลล์ในแนวคิดการออกแบบ
-   USB Type-C สำหรับเชื่อมต่อคอมพิวเตอร์และ Auto Program

**ข้อมูลที่ต้องยืนยันก่อนเผยแพร่เป็นสเปกใช้งานจริง:** ชนิดและรูปแบบการต่อแบตเตอรี่,
วงจรชาร์จ/ป้องกันแบตเตอรี่, ช่วงแรงดันอินพุต, กระแสสูงสุดของภาคจ่ายไฟ และการจ่ายไฟผ่าน
USB

------------------------------------------------------------------------

## 🎯 Use Cases

-   🎓 STEM Education และการเรียนการสอน
-   🔬 ทดลองวงจรอิเล็กทรอนิกส์และเซนเซอร์
-   🌐 IoT และ Smart Device
-   🤖 Robotics และระบบควบคุมมอเตอร์
-   🧪 Embedded System และ Microcontroller
-   🚀 Prototype และโครงงานนักเรียน/นักศึกษา
-   🛠️ พัฒนาต่อยอดเป็นอุปกรณ์เฉพาะทาง

## 🛠️ Customize PCB Service

มีแนวทางให้บริการออกแบบและปรับแต่ง PCB โดยใช้ EDU Board V1.0 เป็นพื้นฐาน
เพื่อให้เหมาะสมกับความต้องการของแต่ละโครงงาน เช่น

-   ปรับเปลี่ยนฟังก์ชันและวงจรตามการใช้งาน
-   เพิ่มหรือลด Input / Output
-   เพิ่ม Sensor, Actuator หรือวงจรขับอุปกรณ์
-   ปรับรูปแบบ Connector และการจัดวางอุปกรณ์
-   เตรียมไฟล์สำหรับกระบวนการผลิต PCB

รายละเอียดขอบเขตงาน, ไฟล์ต้นฉบับ, ค่าใช้จ่าย และเงื่อนไขการผลิต
ให้ตกลงเป็นรายโครงการ

## 💻 Development Environment

แพลตฟอร์มนี้ใช้ ESP32 เป็นฐานการพัฒนา
โดยสามารถเตรียมตัวอย่างโปรแกรมสำหรับสภาพแวดล้อมที่รองรับ ESP32 ได้ เช่น

-   Arduino IDE
-   ESP-IDF

> ความเข้ากันได้ของบอร์ด, การตั้งค่า USB/UART, หมายเลข GPIO และตัวอย่างโปรแกรม
> จะระบุเพิ่มเติมเมื่อมี Pin Map และไฟล์ Hardware Release ที่ยืนยันแล้ว

## 📁 Suggested Repository Structure

``` text
JaiDee-EDU-ESP32-Board/
├── README.md
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   ├── gerber/
│   └── bom/
├── firmware/
│   ├── examples/
│   │   ├── digital_io/
│   │   ├── analog_input/
│   │   ├── dc_motor/
│   │   └── servo/
│   └── README.md
├── docs/
│   ├── getting-started.md
│   ├── pinout.md
│   ├── hardware-specification.md
│   └── safety.md
├── images/
└── LICENSE
```

โครงสร้างนี้เป็นข้อเสนอสำหรับจัดระเบียบ Repository
สามารถปรับตามไฟล์จริงของโครงการได้

## 🚦 Project Status 

  รายการ                           กำลังออกแบบ PCB Board
  -------------------------------- ---------------------------
  EDU Board V1.0 concept           Defined
  ESP32 main controller            Defined
  Analog / Digital I/O features    Preliminary specification
  DC Motor / Servo features        Preliminary specification
  Power details                    Requires verification
  GPIO Pin Map                     To be documented
  Schematic and PCB source         To be added
  BOM and component part numbers   To be added
  Firmware examples                To be added
  User guide and test results      To be added

## ⚠️ Safety & Usage Notes

1.  ตรวจสอบแรงดันและขั้วไฟก่อนจ่ายไฟเข้าบอร์ดทุกครั้ง
2.  ห้ามจ่ายแรงดันเกินพิกัดของ ESP32 และวงจรอินพุต
3.  ตรวจสอบกระแสรวมของมอเตอร์และ Servo ให้เหมาะสมกับภาคจ่ายไฟ
4.  ตรวจสอบอุณหภูมิของอุปกรณ์กำลังและลายทองแดงเมื่อใช้งานโหลดต่อเนื่อง
5.  อย่าต่อหรือถอดมอเตอร์ขณะวงจรกำลังทำงาน หากอาจทำให้เกิดแรงดันกระชาก
6.  ใช้ข้อมูล Schematic, Datasheet และผลทดสอบของบอร์ด Revision
    ที่ใช้งานจริงเป็นหลัก

## 📌 Specifications To Be Confirmed

ข้อมูลต่อไปนี้ยังไม่ควรถือเป็นสเปกที่ยืนยันแล้ว จนกว่าจะตรวจสอบจาก Schematic, PCB
และการทดสอบจริง:

-   ESP32 module รุ่นย่อยและ GPIO mapping
-   USB-to-UART IC และวงจร Auto Program
-   แรงดัน/กระแสสูงสุดของแต่ละ Input และ Output
-   รายละเอียดวงจร Analog Buffer และ Gain
-   รุ่น Driver ของ DC Motor และกระแสต่อเนื่อง
-   กระแสรวมที่รองรับสำหรับ Servo
-   รูปแบบแบตเตอรี่ 3 เซลล์และวงจรชาร์จ/ป้องกัน
-   ขนาด PCB, Connector, BOM และข้อกำหนดการผลิต

## 🤝 Contributing

ยินดีรับข้อเสนอแนะเพื่อพัฒนาสื่อการเรียนรู้ ตัวอย่างโปรแกรม คู่มือ และโครงงานที่ต่อยอดจาก
EDU Board V1.0

หากต้องการเสนอการปรับปรุง กรุณาระบุรายละเอียดการใช้งาน, Revision ของบอร์ด
และข้อมูลประกอบให้ชัดเจน



------------------------------------------------------------------------

**JaiDee-EDU-ESP32-Board**\
*Learn • Build • Prototype • Innovate*
