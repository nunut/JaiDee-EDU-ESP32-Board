# JaiDee-EDU-ESP32-Board

**EDU Board – STEM Education, Electronics, IoT & Robotics Learning Platform**

แพลตฟอร์มบอร์ดทดลองและพัฒนาต้นแบบที่ใช้ ESP32 เป็นหน่วยประมวลผลหลัก ออกแบบมาเพื่อสนับสนุนการเรียนรู้ด้าน Electronics, Embedded Systems, IoT และ Robotics รวมถึงการพัฒนาโครงงานของนักเรียนและนักศึกษา

## 1. Project Overview

โครงการนี้เกิดจากการที่มีนักเรียนและนักศึกษาจำนวนมากพัฒนาโครงงานอิเล็กทรอนิกส์และต้องออกแบบ PCB ใหม่สำหรับแต่ละโครงการ ซึ่งทำให้มีต้นทุนและระยะเวลาในการพัฒนาสูง

JaiDee EDU Board จึงถูกออกแบบให้เป็น **Baseline Development Board** โดยแบ่งการออกแบบออกเป็น 2 ส่วนหลัก

- **Base Board:** รวมวงจรพื้นฐานที่จำเป็นและใช้งานร่วมกันได้ในโครงงานส่วนใหญ่ เช่น ESP32, Power Supply, Analog Input, Digital I/O, Motor Driver และ Servo Interface
- **Customization Area:** พื้นที่สำหรับออกแบบวงจรเพิ่มเติมหรือปรับแต่ง PCB ให้ตรงกับความต้องการเฉพาะของแต่ละโครงงาน

แนวทางนี้ช่วยลดงานออกแบบซ้ำ ลดต้นทุน PCB และทำให้ผู้เรียนสามารถมุ่งเน้นไปที่การพัฒนาฟังก์ชันของโครงงานได้มากขึ้น

## 2. Hardware Overview

**Hardware Platform:** ESP32  
**Board Concept:** Modular Baseline + Customization Area  
**Target Applications:** STEM, Electronics, IoT, Robotics และ Embedded Systems

### Hardware Features

| Function | Quantity | Description |
|---|---:|---|
| Main Controller | 1 | ESP32 |
| USB Programming | 1 | USB Type-C พร้อม Auto Program |
| Analog Input | 4 | Analog Interface พร้อม Buffer และ Gain Selection |
| Digital Input | 4 | Digital Input Interface |
| Digital Output | 4 | 5V Output ผ่าน NPN Transistor Driver |
| DC Motor Driver | 2 | Forward / Backward Control |
| Servo Interface | 2 | PWM Signal พร้อม 5V Supply |
| Power Input | 1 | DC Adapter 12V |
| Battery Interface | 1 | รองรับแนวคิดแบตเตอรี่ 3 เซลล์ รายละเอียดรอยืนยัน |
| Customization Area | 1 | พื้นที่สำหรับเพิ่มเติมวงจรเฉพาะโครงงาน |

### 2.1 Analog Interface

รองรับ Analog Input จำนวน 4 ช่อง แบ่งเป็น

- Analog Input 2 ช่อง พร้อม Buffer
- Analog Input 2 ช่อง พร้อมวงจรเลือก Gain 10 และ 100

รายละเอียดเบื้องต้น:
- ช่วงแรงดันอินพุตที่ระบุ: 0–3.29V
- ช่วงสัญญาณที่ต้องการรองรับ: 1mV–3.3V

**หมายเหตุ:** ช่วงแรงดัน ความแม่นยำ ความละเอียด Input Impedance และ Gain จริง ต้องยืนยันจาก Schematic และผลทดสอบวงจร

### 2.2 Digital I/O

รองรับ Digital Interface รวม 8 ช่อง

| Interface | Quantity | Description |
|---|---:|---|
| Digital Input | 4 | รับสัญญาณดิจิทัล |
| Digital Output | 4 | Output 5V ผ่านวงจร NPN Transistor Driver |

GPIO ของ ESP32 ทำงานที่ระดับ Logic 3.3V และไม่ใช่ 5V-tolerant ดังนั้นการเชื่อมต่ออุปกรณ์ภายนอกต้องผ่านวงจรปรับระดับหรือวงจรขับที่เหมาะสม

### 2.3 DC Motor Driver

รองรับ DC Motor จำนวน 2 ช่อง

- ควบคุมทิศทาง Forward / Backward
- รองรับการควบคุมความเร็วตามความสามารถของ Driver
- กระแสขับที่ระบุในแนวคิดการออกแบบประมาณ 1–2A

กระแสใช้งานจริงขึ้นอยู่กับ Motor Driver, PCB Layout, ระบบระบายความร้อน และแหล่งจ่ายไฟ

### 2.4 Servo Interface

รองรับ Servo Motor จำนวน 2 ช่อง

- PWM Control
- Servo Supply 5V
- ใช้ร่วมกับระบบควบคุมจาก ESP32

ควรออกแบบแหล่งจ่ายไฟให้รองรับกระแสเริ่มต้นและกระแส Stall ของ Servo รวมถึงเชื่อมต่อ Ground ร่วมกันอย่างเหมาะสม

### 2.5 Power & Programming

**Power Section**
- DC Adapter Input 12V
- Power Management และ Power Distribution
- Battery Interface สำหรับแบตเตอรี่ 3 เซลล์ตามแนวคิดการออกแบบ

**Programming Interface**
- USB Type-C
- USB Programming Interface
- Auto Program สำหรับอัปโหลด Firmware

รายละเอียดวงจร USB-to-UART, การจัดการพลังงานจาก USB และ Battery Charging จะระบุเพิ่มเติมเมื่อ Hardware Design ได้รับการยืนยัน

## 3. Customization PCB

หนึ่งในวัตถุประสงค์หลักของโครงการคือการนำ Base Board ไปใช้เป็นพื้นฐานในการพัฒนา PCB สำหรับโครงงานเฉพาะทาง

ตัวอย่างการปรับแต่ง ได้แก่

- เพิ่มหรือลด Analog / Digital Input และ Output
- เพิ่ม Sensor และ Actuator
- เพิ่ม Motor Driver หรือวงจรควบคุมเฉพาะทาง
- เพิ่ม Communication Interface เช่น RS485, UART, SPI และ I2C
- ปรับเปลี่ยน Connector และรูปแบบการเชื่อมต่อ
- ออกแบบวงจรเฉพาะตามข้อกำหนดของโครงงาน
- จัดทำ PCB Layout และไฟล์สำหรับกระบวนการผลิต

### แนวทางการพัฒนา

1. เลือก Base Board ที่เหมาะสมกับโครงงาน
2. วิเคราะห์ความต้องการและ Interface ของอุปกรณ์
3. ออกแบบวงจรเพิ่มเติมใน Customization Area
4. ปรับปรุง Schematic และ PCB Layout
5. ตรวจสอบและทดสอบการทำงาน
6. จัดเตรียมไฟล์สำหรับผลิต PCB

แนวทางนี้ช่วยให้สามารถนำวงจรพื้นฐานกลับมาใช้ซ้ำได้ โดยไม่จำเป็นต้องออกแบบระบบทั้งหมดใหม่ในทุกโครงงาน

## 4. Development Environment

รองรับการพัฒนา Firmware ด้วยเครื่องมือที่รองรับ ESP32 เช่น

- Arduino IDE
- ESP-IDF

ตัวอย่างโปรแกรมที่วางแผนจัดเตรียม:
- Digital Input / Output
- Analog Input
- PWM Control
- DC Motor Control
- Servo Control
- Sensor Interface
- IoT Communication

หมายเลข GPIO, Pin Mapping และการตั้งค่าการเชื่อมต่ออุปกรณ์จะอ้างอิงจาก Hardware Revision ที่ผ่านการยืนยันแล้ว

## 5. Repository Structure

```text
JaiDee-EDU-ESP32-Board/
│
├── README.md
│
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   ├── gerber/
│   └── bom/
│
├── firmware/
│   ├── examples/
│   │   ├── digital_io/
│   │   ├── analog_input/
│   │   ├── dc_motor/
│   │   ├── servo/
│   │   └── sensor/
│   └── README.md
│
├── docs/
│   ├── getting-started.md
│   ├── pinout.md
│   ├── hardware-specification.md
│   └── safety.md
│
├── images/
│   └── PCBVersion2.png
│
└── LICENSE
```

## 6. Project Status

| Item | Status |
|---|---|
| EDU Board Baseline Concept | Defined |
| ESP32 Main Controller | Defined |
| Analog Interface | Preliminary Design |
| Digital I/O | Preliminary Design |
| DC Motor Driver | Preliminary Design |
| Servo Interface | Preliminary Design |
| Power Management | Requires Verification |
| Battery Charging & Protection | Requires Verification |
| GPIO Pin Mapping | In Progress |
| Schematic | In Progress |
| PCB Layout | In Progress |
| BOM | Pending |
| Firmware Examples | Planned |
| User Documentation | Planned |

## 7. Specifications to Be Confirmed

ข้อมูลต่อไปนี้ต้องผ่านการตรวจสอบจาก Schematic, PCB และการทดสอบ Hardware ก่อนประกาศเป็นคุณสมบัติอย่างเป็นทางการ

- ESP32 Module รุ่นและ GPIO Mapping
- USB-to-UART และ Auto Program Circuit
- Analog Buffer และ Gain Selection
- Input Voltage และ Input Protection
- Digital Input / Output Electrical Characteristics
- Motor Driver รุ่นและกระแสใช้งานต่อเนื่อง
- Servo Power Supply และกระแสสูงสุด
- Battery Configuration และ BMS
- Battery Charger และ Charging Current
- Power Distribution และกระแสสูงสุดของระบบ
- PCB Dimensions, Connector และ BOM

## 8. Safety & Usage

1. ตรวจสอบแรงดันและขั้วไฟก่อนจ่ายไฟเข้าบอร์ด
2. ห้ามป้อนแรงดันเกินพิกัดของ ESP32 และวงจร Input
3. GPIO ของ ESP32 ไม่รองรับสัญญาณ 5V โดยตรง
4. ตรวจสอบกระแสรวมของ Motor และ Servo ก่อนใช้งาน
5. ตรวจสอบอุณหภูมิของอุปกรณ์กำลังและลายทองแดงเมื่อใช้งานต่อเนื่อง
6. หลีกเลี่ยงการต่อหรือถอด Motor ขณะวงจรกำลังทำงาน
7. ใช้ Battery, BMS และ Charger ที่มีคุณสมบัติเหมาะสมกับระบบ
8. อ้างอิง Schematic และ Hardware Revision ที่ใช้งานจริงเสมอ

## 9. Contributing

ยินดีรับข้อเสนอแนะและการมีส่วนร่วมในการพัฒนาแพลตฟอร์ม ทั้งด้าน Hardware, Firmware, Documentation และตัวอย่างโครงงาน

การเสนอปรับปรุงควรระบุ:
- Hardware Revision
- รายละเอียดการใช้งาน
- ปัญหาหรือข้อเสนอแนะ
- Schematic หรือข้อมูลประกอบที่เกี่ยวข้อง

## 10. Project Vision

JaiDee EDU Board มุ่งพัฒนาเป็นแพลตฟอร์ม Hardware พื้นฐานสำหรับการเรียนรู้และสร้างต้นแบบที่สามารถนำกลับมาใช้ซ้ำและต่อยอดได้

แทนที่จะเริ่มออกแบบ PCB ใหม่ทุกครั้ง ผู้พัฒนาสามารถใช้ Base Board ที่มีวงจรพื้นฐานครบถ้วน แล้วเพิ่มเติมเฉพาะส่วนที่จำเป็นสำหรับแต่ละโครงงาน

ช่วยลดต้นทุน ลดเวลาในการพัฒนา และเพิ่มโอกาสให้นักเรียนและนักศึกษาได้ลงมือสร้างผลงานจริง

---

**JaiDee-EDU-ESP32-Board**  
*Learn • Build • Prototype • Innovate*
