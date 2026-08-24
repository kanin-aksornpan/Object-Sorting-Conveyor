# Object-Sorting-Conveyor
## 📌 Overview

โครงงานนี้เป็นการพัฒนาระบบสายพานคัดแยกกล่องแบบต้นแบบ (Prototype) ที่สามารถตรวจสอบคุณสมบัติของกล่องหลายด้าน และกำหนดเส้นทางการคัดแยกโดยอัตโนมัติ

ระบบใช้ **Arduino UNO R3** เป็นตัวควบคุมหลักสำหรับจัดการ Sensor, Motor, Servo และ Logic ของการคัดแยก ขณะที่ **ODROID-C4** ใช้ประมวลผลภาพจากกล้องด้วย AI Model เพื่อประเมินสภาพของกล่องว่าเป็น `Good` หรือ `Damage` จากนั้นส่งผลกลับมายัง Arduino ผ่าน GPIO เพื่อใช้ประกอบการตัดสินใจของระบบ

### สิ่งที่ระบบตรวจสอบ

*  สีของกล่อง — ส้ม, เขียว, เหลือง
*  น้ำหนัก — เบา, หนัก และไม่ผ่านเกณฑ์
*  สภาพกล่อง — ปกติ หรือยับ/เสียหาย
*  เส้นทางการคัดแยก — แยกตามน้ำหนักและสี
*  กล่องที่ไม่ผ่านเกณฑ์ — ส่งไปยังโซนสำหรับของไม่ได้มาตรฐาน

---

## 🏗️ System Architecture

```text
                   ┌─────────────────┐
                   │    Web Camera   │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │    ODROID-C4    │
                   │                 │
                   │  AI / TFLite    │
                   │ Good / Damage   │
                   └────────┬────────┘
                            │ GPIO
                            ▼
┌──────────────┐    ┌─────────────────┐
│ IR Sensors   │───►│                 │
│ Color Sensor │───►│   Arduino UNO   │
│ Load Cell    │───►│                 │
└──────────────┘    └────────┬────────┘
                             │
                ┌────────────┼────────────┐
                ▼            ▼            ▼
             Motors        Servos       Sorting
                │            │            │
                └────────────┴────────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │ Sorting Lanes  │
                    │                │
                    │ Light / Heavy  │
                    │ Color          │
                    │ Reject         │
                    └────────────────┘
```

---

## ⚙️ Hardware

| Component              | Quantity | Purpose                 |
| ---------------------- | -------: | ----------------------- |
| Arduino UNO R3         |        1 | Main controller         |
| ODROID-C4              |        1 | AI image processing     |
| Web Camera 720P        |        1 | Capture box images      |
| IR Sensor              |        9 | Detect object positions |
| Servo SG90             |        5 | Divert/sort boxes       |
| Motor Gearbox          |        4 | Conveyor movement       |
| PCF8574                |        1 | Expand digital I/O      |
| L298N Motor Driver     |        2 | Motor control           |
| Load Cell 1 KG + HX711 |        1 | Weight measurement      |
| TCS34725 Color Sensor  |        1 | Color detection         |
| Breadboard             |        2 | Circuit prototyping     |


---

## 🔄 System Workflow

ระบบทำงานเป็นลำดับดังนี้

```text
Object Detected
      │
      ▼
   IR1 Detect
      │
      ▼
Start Conveyor
      │
      ▼
   IR9 Detect
      │
      ▼
┌─────────────────────┐
│ Inspect Box         │
│                     │
│ • Color             │
│ • Weight            │
│ • Box Condition     │
└──────────┬──────────┘
           │
           ▼
      Create Object
           │
           ▼
        IR2 Detect
           │
     ┌─────┴─────┐
     │           │
     ▼           ▼
 Reject       Accepted
     │           │
     ▼           ▼
  Reject      Check Weight
   Lane           │
             ┌────┴────┐
             │         │
             ▼         ▼
           Light     Heavy
             │         │
             └────┬────┘
                  │
                  ▼
             Check Color
                  │
          ┌───────┼───────┐
          ▼       ▼       ▼
        Orange  Green   Yellow
          │       │       │
          └───────┼───────┘
                  ▼
             Servo Push
```

การตรวจสอบหลักเกิดขึ้นบริเวณ IR9 จากนั้นข้อมูลของกล่องจะถูกเก็บเป็น Object ก่อนส่งต่อไปยังส่วนจัดการ Lane ที่ IR2

---

## 🧠 AI-Based Box Condition Detection

ส่วน AI ถูกนำมาใช้สำหรับงานที่ Sensor ทั่วไปในระบบนี้ไม่ได้ตรวจสอบโดยตรง นั่นคือ **การประเมินสภาพของกล่องจากภาพ**

### AI Pipeline

```text
Camera
   │
   ▼
Image
   │
   ▼
Resize
   │
   ▼
TFLite Model
   │
   ├── Good
   │
   └── Damage
   │
   ▼
GPIO Signal
   │
   ▼
Arduino
```

โมเดลถูกสร้างและฝึกด้วย **Teachable Machine** และ Export เป็น TensorFlow Lite (`model.tflite`) พร้อมไฟล์ `labels.txt` จากนั้นนำไปประมวลผลบน ODROID-C4 ผ่าน Python

ผลลัพธ์จาก AI ถูกแปลงเป็น Digital Signal:

```text
Good   → GPIO LOW
Damage → GPIO HIGH
```

Arduino จะอ่านสัญญาณดังกล่าวและนำไปใช้ร่วมกับข้อมูลจาก Sensor อื่นในการตัดสินใจคัดแยก

> **หมายเหตุ:** โครงงานนี้ใช้ AI เป็นส่วนหนึ่งของระบบต้นแบบสำหรับตรวจสอบสภาพกล่อง ไม่ได้อ้างว่าโมเดลมีความแม่นยำระดับอุตสาหกรรม

---

## 🎨 Color Detection

ระบบใช้ **TCS34725** สำหรับตรวจสอบสีของกล่อง

ค่าที่อ่านจาก Sensor ถูกนำมาแปลงให้อยู่ในช่วง `0–255` และนำไปใช้จำแนกสีที่ระบบกำหนดไว้ ได้แก่

* 🟠 Orange
* 🟢 Green
* 🟡 Yellow

ข้อมูลสีจะถูกเก็บรวมกับข้อมูลน้ำหนักและสภาพกล่องใน Object ของแต่ละชิ้น

---

## ⚖️ Weight Detection

ระบบใช้

**Load Cell 1 KG + HX711**

สำหรับวัดน้ำหนักของกล่อง

กระบวนการอ่านน้ำหนักมีการ:

* Calibration
* Zero / Tare
* อ่านค่าหลายครั้ง
* ใช้ค่าเฉลี่ยเพื่อลดความผันผวนของข้อมูล

ในโค้ดมีการกำหนดให้อ่านค่า `10` ครั้งเพื่อใช้คำนวณค่าเฉลี่ย และมีการกำหนด Calibration Value จากการทดสอบกับน้ำหนักมาตรฐาน

ระบบแบ่งผลการตรวจสอบน้ำหนักออกเป็น:

```text
LIGHT
HEAVY
OUT OF RANGE
```

---

## 📡 IR Sensor & Event Handling

ระบบใช้ IR Sensor จำนวน 9 ตัวในการตรวจจับตำแหน่งของกล่องตามจุดต่าง ๆ บนสายพาน

หนึ่งในจุดที่น่าสนใจของโครงงานคือ **IR1 ใช้ Interrupt** แทนการตรวจสอบแบบวนอ่านเพียงอย่างเดียว

```cpp
attachInterrupt(
    digitalPinToInterrupt(IR1_PIN_ARDUINO),
    ir1_isr,
    CHANGE
);
```

เมื่อสถานะของ IR1 เปลี่ยน จะเกิด Interrupt และ ISR จะทำการตั้ง Flag เพื่อให้ Main Loop ดำเนินการต่อ

แนวทางนี้ช่วยแยกส่วนของ **Event Detection** ออกจากการประมวลผลหลักของระบบ

---

## 🧩 Object & Queue Management

ข้อมูลของกล่องแต่ละชิ้นถูกจัดเก็บเป็น Object โดยมีข้อมูลหลัก:

```text
Package
├── Color
├── Weight
└── Damaged
```

จากนั้น Object จะถูกจัดเก็บใน Array และส่งต่อเข้า Queue เพื่อรักษาลำดับของกล่องที่กำลังเคลื่อนที่บนระบบ

ระบบมีการใช้แนวคิด:

```text
enqueuePkg()
     │
     ▼
   Queue
     │
     ▼
dequeuePkg()
```

โดย `peekPkg()` สามารถอ่านข้อมูลของ Object ใน Queue โดยไม่ลบ Object ออกจาก Queue

---

## 🛣️ Sorting Logic

หลังจากกล่องผ่านการตรวจสอบ ระบบจะกำหนด Lane จากข้อมูลของกล่อง

### Weight

```text
             Box
              │
        ┌─────┴─────┐
        ▼           ▼
      LIGHT       HEAVY
```

### Color

แต่ละ Lane จะมีจุดคัดแยกตามสี:

```text
LIGHT LANE
├── Orange → IR3
├── Green  → IR4
└── Yellow → IR5

HEAVY LANE
├── Orange → IR6
├── Green  → IR7
└── Yellow → IR8
```

Mapping ดังกล่าวถูกกำหนดไว้ใน `laneManager.h`

---

## 🔧 Servo & Motor Control

ระบบใช้ Servo สำหรับปัดกล่องลงถังตามตำแหน่งที่กำหนด และใช้ Motor Gearbox สำหรับขับสายพาน

ตัวอย่างการทำงาน:

```text
Box → Target IR
          │
          ▼
    Servo Activated
          │
          ▼
      Push Box
          │
          ▼
      Stop Motor
```

Servo จำนวน 4 ตัวถูกใช้สำหรับปัดกล่องลงถัง ส่วน Servo อีก 1 ตัวใช้หมุนสายพานเพื่อเลือกเส้นทางระหว่าง Lane ของกล่องเบาและกล่องหนัก

---

## 💤 Power Saving

เมื่อระบบไม่มีวัตถุเข้ามาและอยู่ในสถานะ Idle ตามเงื่อนไขที่กำหนด ระบบสามารถเข้าสู่ **AVR Power-down Mode**

โดยรอ Interrupt จาก IR1 เพื่อปลุก CPU กลับมาทำงานอีกครั้ง

เงื่อนไขหนึ่งที่ใช้ก่อนเข้าสู่ Sleep คือระบบต้อง Idle เกิน `20 วินาที` และไม่มี Object ค้างอยู่ในส่วนต่าง ๆ ของระบบ

---

---

## 🛠️ Technologies & Concepts

### Embedded

* Arduino UNO R3
* C/C++
* GPIO
* Interrupt
* Sensor Interface
* Motor Control
* Servo Control
* Power-down / Sleep Mode

### Sensors

* IR Sensor
* TCS34725
* Load Cell
* HX711
* PCF8574

### AI / Edge Processing

* Python
* TensorFlow Lite
* Teachable Machine
* ODROID-C4
* Web Camera

### Software Concepts

* State Management
* Object Management
* Queue
* Event-driven processing
* Modular programming

---

## 📊 Example Sorting Cases

| Box | Weight       | Color  | Condition | Result         |
| --- | ------------ | ------ | --------- | -------------- |
| 1   | Heavy        | Yellow | Good      | Heavy → Yellow |
| 2   | Heavy        | Green  | Good      | Heavy → Green  |
| 3   | Heavy        | Orange | Good      | Heavy → Orange |
| 4   | Light        | Yellow | Good      | Light → Yellow |
| 5   | Light        | Green  | Good      | Light → Green  |
| 6   | Light        | Orange | Good      | Light → Orange |
| 7   | Light        | Yellow | Damage    | Reject         |
| 8   | Out of range | Orange | Good      | Reject         |

ตัวอย่างเหล่านี้สอดคล้องกับกรณีการทำงานที่แสดงไว้ในรายงานโครงงาน

---

## 💡 What I Learned

จากการพัฒนาโครงงานนี้ ได้ฝึกการทำงานร่วมกันระหว่าง Hardware และ Software โดยเฉพาะ:

* การอ่านและจัดการข้อมูลจาก Sensor หลายประเภท
* การควบคุม Motor และ Servo ตามสถานะของระบบ
* การใช้ Interrupt สำหรับตรวจจับ Event
* การออกแบบโครงสร้างข้อมูลสำหรับ Object ของแต่ละกล่อง
* การจัดการ Queue เพื่อรักษาลำดับของกล่อง
* การแบ่งโปรแกรมออกเป็น Module ตามหน้าที่
* การเชื่อมต่อ Arduino กับ ODROID
* การนำ TensorFlow Lite มาใช้งานบน Edge Device
* การนำผลจาก AI มาร่วมกับ Logic ของ Embedded System
* การแก้ปัญหาการทำงานร่วมกันระหว่าง Sensor, Motor และกลไกคัดแยก

---

## ⚠️ Project Limitations

โปรเจกต์นี้เป็น **Mini Project / Prototype** ที่พัฒนาขึ้นเพื่อการเรียนรู้ ดังนั้นยังมีข้อจำกัดบางประการ

* ระบบถูกสร้างในระดับต้นแบบ ไม่ได้ออกแบบเพื่อใช้งานในสายการผลิตจริงโดยตรง
* AI Model มีหน้าที่จำแนก `Good / Damage` ตาม Dataset ที่ใช้ฝึก
* รายงานไม่ได้มีการประเมิน Accuracy, Precision, Recall หรือ F1-score อย่างเป็นระบบ
* ความสามารถของระบบขึ้นอยู่กับสภาพแสง ตำแหน่งกล้อง และลักษณะของกล่อง
* เกณฑ์น้ำหนักและการคัดแยกถูกกำหนดตามการทดลองของโครงงาน
* ระบบยังไม่ได้ผ่านการรับรองหรือทดสอบตามมาตรฐานสำหรับระบบอุตสาหกรรม

ดังนั้นควรมองโครงงานนี้เป็น **ต้นแบบสำหรับศึกษา Embedded System, Automation และการประยุกต์ใช้ AI** มากกว่าระบบ Production-ready

---

## 🚀 Possible Improvements

แนวทางที่สามารถพัฒนาต่อได้ เช่น

* เก็บ Dataset ของกล่องที่หลากหลายมากขึ้น
* ประเมิน AI Model ด้วย Accuracy, Precision, Recall และ F1-score
* ทดสอบระบบภายใต้สภาพแสงที่แตกต่างกัน
* เพิ่มการ Logging ข้อมูลการคัดแยก
* เพิ่ม Dashboard สำหรับแสดงจำนวนกล่องแต่ละประเภท
* ปรับปรุงกลไก Conveyor และ Sorting Mechanism
* เพิ่มระบบตรวจสอบความผิดพลาดของ Sensor
* ปรับปรุงการสื่อสารระหว่าง Edge Device และ Microcontroller
* ทดสอบความเสถียรของระบบเมื่อทำงานต่อเนื่องเป็นเวลานาน

---

## 📷 Prototype

ภาพตัวอย่างชิ้นงานและการทำงานสามารถดูได้จากเอกสารโครงงานฉบับเต็ม โดยในรายงานมีทั้งภาพมุมมองด้านบน/ด้านข้างของระบบ และตัวอย่างการคัดแยกกล่องในกรณีต่าง ๆ

> แนะนำให้เพิ่มรูปจริงของชิ้นงานลงใน Repository เช่น `images/prototype.jpg` แล้วใส่ไว้ตรงส่วนนี้ เพื่อให้ GitHub README ดูเป็น Portfolio มากขึ้น

---

## 👨‍💻 Project Context

**Course:** 240-319 Embedded System Developer Module
**Project Type:** Mini Project
**Academic Year:** 2025–2026 (Academic Year 2568)

### Team

* คณาธิป กอกเผือก
* **คณิน อักษรพันธ์**
* สรรพิภพ บัตริยะ

---

## 📚 References

* Texas Instruments — PCF8574 Datasheet
* Adafruit — TCS34725 Datasheet
* SunFounder — Servo Documentation

รายละเอียด References อยู่ในรายงานโครงงานฉบับเต็ม

---

## 📝 Note

โปรเจกต์นี้จัดทำขึ้นเพื่อการศึกษาและเป็นต้นแบบในการประยุกต์ใช้ **Embedded Systems + Sensors + Automation + AI** โดยเนื้อหาใน Repository นี้อธิบายตามการทำงานของต้นแบบที่พัฒนาขึ้นจริง และไม่ได้อ้างถึงประสิทธิภาพที่ไม่ได้มีการทดสอบหรือวัดผลไว้ในโครงงาน
