# MQTT Broker on Podman + WSL Ubuntu

![Title](Thumbnail.png)

YouTube Video : https://youtu.be/bqaUgJ9S1r4?si=RPIvAvyYuBdMYcUE

ติดตั้ง MQTT Broker ด้วย Eclipse Mosquitto บน WSL Ubuntu ผ่าน Podman Compose สำหรับงานสื่อสารข้อมูลแบบ Real-time

เหมาะสำหรับ:
- IoT
- Web Application
- Dashboard
- Home Automation
- Industrial Automation
- Smart Farm
- Robotics
- AI / Data Pipeline
- Edge Computing
- Monitoring System
- Homelab

---

# Environment

- Windows 10/11
- WSL2
- Ubuntu 24.04 LTS
- Podman
- Podman Compose
- Eclipse Mosquitto

---

# What is MQTT?

MQTT คือ Protocol สำหรับรับส่งข้อความแบบเบา รวดเร็ว และเหมาะกับงาน Real-time Messaging

MQTT ใช้แนวคิด:

```text
Publisher → MQTT Broker → Subscriber
```

ตัวอย่างการใช้งาน:
- Sensor ส่งข้อมูลไป Dashboard
- ESP32 ส่งข้อมูลไป Server
- Web App รับข้อมูลแบบ Real-time
- Node-RED เชื่อมต่ออุปกรณ์หลายระบบ
- Robot ส่งสถานะการทำงาน
- AI System รับข้อมูลจาก Edge Device

---

# MQTT Architecture

```mermaid
flowchart LR

    A[Publisher]
    B[MQTT Broker]
    C[Subscriber]

    A --> B
    B --> C
```

---

# Example Use Cases

```mermaid
flowchart LR

    A[ESP32 / IoT Device]
    B[PLC / Machine]
    C[Smart Farm Sensor]
    D[Robot]
    E[Web App]
    F[AI Service]

    G[MQTT Broker]

    H[Dashboard]
    I[Database]
    J[Cloud]
    K[Mobile App]

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H
    G --> I
    G --> J
    G --> K
```

---

# Project Directory

แนะนำให้ใช้โฟลเดอร์นี้:

```bash
~/mqtt-broker-podman-compose
```

เวลาใช้คำสั่งใน README นี้ ให้ยืนอยู่ที่โฟลเดอร์หลักของโปรเจกต์:

```bash
cd ~/mqtt-broker-podman-compose
```

โครงสร้างไฟล์:

```text
mqtt-broker-podman-compose/
├── compose.yml
├── config/
│   ├── mosquitto.conf
│   └── passwordfile
├── data/
└── log/
```

---

# Install Podman

อัปเดตแพ็กเกจ:

```bash
sudo apt update && sudo apt upgrade -y
```

ติดตั้ง Podman:

```bash
sudo apt install -y podman
```

ตรวจสอบเวอร์ชัน:

```bash
podman --version
```

---

# Install Podman Compose

ติดตั้ง:

```bash
sudo apt install -y podman-compose
```

ตรวจสอบ:

```bash
podman-compose version
```

---

# Create Project Directory

สร้างโฟลเดอร์โปรเจกต์:

```bash
mkdir -p ~/mqtt-broker-podman-compose/config
mkdir -p ~/mqtt-broker-podman-compose/data
mkdir -p ~/mqtt-broker-podman-compose/log
```

เข้าไปที่โฟลเดอร์หลัก:

```bash
cd ~/mqtt-broker-podman-compose
```

> สำคัญ: คำสั่งต่อจากนี้ให้รันจากโฟลเดอร์ `~/mqtt-broker-podman-compose`

---

# Create mosquitto.conf

สร้างไฟล์:

```bash
nano config/mosquitto.conf
```

วางเนื้อหาดังนี้:

```conf
listener 1883 0.0.0.0

allow_anonymous false

password_file /mosquitto/config/passwordfile

persistence true
persistence_location /mosquitto/data/

log_dest file /mosquitto/log/mosquitto.log
```

---

# Create MQTT Username and Password

ต้องรันคำสั่งนี้จากโฟลเดอร์หลัก:

```bash
cd ~/mqtt-broker-podman-compose
```

สร้าง User สำหรับ MQTT:

```bash
podman run --rm -it \
-v ./config:/mosquitto/config \
docker.io/eclipse-mosquitto:2 \
mosquitto_passwd -c /mosquitto/config/passwordfile kope
```

ระบบจะให้ตั้งรหัสผ่านของ user `kope`

---

# Set Permissions

สำหรับ Lab บน WSL Ubuntu ให้ตั้ง permission แบบง่าย:

```bash
chmod 777 ./config/passwordfile
chmod -R 777 ./config ./data ./log
```

---

# Create compose.yml

สร้างไฟล์:

```bash
nano compose.yml
```

วางเนื้อหาดังนี้:

```yaml
services:

  mosquitto:
    image: docker.io/eclipse-mosquitto:2

    container_name: mosquitto

    restart: unless-stopped

    ports:
      - "1883:1883"

    volumes:
      - ./config:/mosquitto/config
      - ./data:/mosquitto/data
      - ./log:/mosquitto/log
```

---

# Start MQTT Broker

รัน Container:

```bash
cd ~/mqtt-broker-podman-compose

podman-compose up -d
```

---

# Check Running Container

```bash
podman ps
```

Expected:

```text
STATUS: Up
PORTS: 0.0.0.0:1883->1883/tcp
```

---

# View Logs

```bash
podman logs -f mosquitto
```

Expected:

```text
Info: running mosquitto as user: mosquitto.
```

---

# MQTT Subscribe Test

เปิด Terminal 1:

```bash
podman exec -it mosquitto mosquitto_sub \
-h localhost \
-u kope \
-P 'YOUR_PASSWORD' \
-t test/topic
```

---

# MQTT Publish Test

เปิด Terminal 2:

```bash
podman exec -it mosquitto mosquitto_pub \
-h localhost \
-u kope \
-P 'YOUR_PASSWORD' \
-t test/topic \
-m "Hello MQTT"
```

---

# Expected Result

Terminal Subscribe จะแสดง:

```text
Hello MQTT
```

แสดงว่า MQTT Broker ทำงานสำเร็จ

---

# Test from WSL Host

ติดตั้ง MQTT Client บน WSL:

```bash
sudo apt install -y mosquitto-clients
```

Subscribe:

```bash
mosquitto_sub \
-h localhost \
-p 1883 \
-u kope \
-P 'YOUR_PASSWORD' \
-t test/topic
```

Publish:

```bash
mosquitto_pub \
-h localhost \
-p 1883 \
-u kope \
-P 'YOUR_PASSWORD' \
-t test/topic \
-m "Hello from WSL"
```

---

# Useful Commands

## Stop Container

```bash
podman stop mosquitto
```

---

## Start Existing Container

```bash
podman start mosquitto
```

---

## Restart Container

```bash
podman restart mosquitto
```

---

## Stop by Compose

```bash
cd ~/mqtt-broker-podman-compose

podman-compose down
```

---

## Start by Compose

```bash
cd ~/mqtt-broker-podman-compose

podman-compose up -d
```

---

## Remove Container

```bash
podman stop mosquitto
podman rm mosquitto
```

---

## Remove Everything and Start Fresh

```bash
podman stop mosquitto
podman rm mosquitto

rm -rf ~/mqtt-broker-podman-compose
```

---

# Real-World Applications

MQTT สามารถใช้ได้หลากหลาย ไม่จำกัดเฉพาะ IIoT เช่น:

- IoT Sensor Network
- Web Dashboard
- Home Automation
- Smart Farm
- Robotics
- AI Data Pipeline
- Remote Monitoring
- Energy Monitoring
- Smart City
- Logistics Tracking
- Industrial Monitoring
- Edge Computing

---

# Next Step

หลังจากติดตั้ง MQTT Broker สำเร็จ สามารถต่อยอดไปยัง:

- Node-RED MQTT
- ESP32 MQTT
- Web Dashboard
- Database Logging
- PLC Data Monitoring
- ROS2 MQTT Bridge
- AI Agent Integration
- Cloud Monitoring

---

# Key Idea

```text
MQTT Broker is a central message hub for real-time systems.
```

ระบบต่าง ๆ สามารถ Publish และ Subscribe ข้อมูลผ่าน MQTT Broker เพื่อเชื่อมต่อกันได้ง่ายขึ้น

---

# Author

KOPE-SOLUTION

GitHub: https://github.com/KOPE-SOLUTION

Email: kittisak.hanheam@gmail.com

YouTube Channel: https://youtube.com/@kopesolution?si=yYR2q-bErQooiyFt

---

## ใช้ MQTT Explorer ผ่าน TLS ทั้งใน LAN และนอกสถานที่

บทเรียน Podman Compose ในหน้านี้เปิด MQTT บนพอร์ต 1883 ซึ่งยังไม่เข้ารหัส แม้ตั้งรหัสผ่านแล้วก็ตาม ก่อนใช้คู่มือนี้ ให้ผู้ดูแลเตรียม MQTT listener หรือ proxy ที่รับ TLS พร้อมใบรับรองที่ตรงกับชื่อปลายทาง และกำหนดสิทธิ์อ่านเขียนตามโครงการ อย่าทำ Port Forward จากอินเทอร์เน็ตไปยัง 1883 โดยตรง

### สร้างโปรไฟล์คู่โดยเก็บของเดิมไว้

เลือก **New Connection** ใน MQTT Explorer แล้วสร้างสองรายการตามตัวอย่าง เปลี่ยนค่าตัวอย่างเป็นค่าที่ผู้ดูแลให้มา โดเมน .example ใช้แสดงรูปแบบเท่านั้น

| ค่า | LAN | WAN |
|---|---|---|
| Name | Demo LAN | Demo WAN |
| Host | broker.lan.example | mqtt.example |
| Port | 8883 | 8883 หรือพอร์ต TLS ภายนอกที่กำหนด |
| Client ID | demo-lan-01 | demo-wan-01 |
| Subscription | `projects/demo/#` | `projects/demo/#` |

1. เลือก MQTT ผ่าน TCP เปิด **Encryption (TLS)** และ **Validate certificate** ทั้งสองโปรไฟล์
2. หากใช้ CA ภายใน ให้เลือกใบรับรอง CA ที่ได้รับจากผู้ดูแลในช่อง CA ของโปรไฟล์ ห้ามนำกุญแจส่วนตัวของ CA มาใส่ในเครื่องลูกข่าย
3. ใช้บัญชีที่มีสิทธิ์เฉพาะโครงการ ใน Advanced ลบการติดตามแบบครอบคลุมทั้งหมดของโปรไฟล์ใหม่ แล้วเพิ่มหัวข้อตามตารางที่ QoS 0 ตั้ง Client ID ต่างกันทุกเครื่องที่เชื่อมพร้อมกัน
4. บันทึกแล้วเชื่อมต่อ LAN ก่อน จากนั้นสลับไปใช้ฮอตสปอตมือถือที่ปิด Wi-Fi ต้นทางเพื่อทดสอบ WAN การทดสอบผ่านชื่อสาธารณะจากในบ้านเพียงอย่างเดียวยังยืนยันเส้นทางภายนอกไม่ได้

### ทดสอบส่งและรับโดยไม่สั่งงานอุปกรณ์

ในโปรไฟล์ที่เชื่อมแล้ว เปิด Publish ตั้ง QoS 0 และปิด Retain ส่งไปที่ `projects/demo/tls-check/run-01` ด้วยข้อความ `{"test":"run-01"}` ใช้รหัสใหม่ทุกครั้ง ห้ามใช้ # หรือ + ในหัวข้อที่ส่ง ตรวจว่าข้อความที่ได้รับตรงกับรหัสรอบนั้น จากนั้นทำซ้ำกับอีกโปรไฟล์ หากมีเครื่องที่สอง ให้เปิด LAN ค้างไว้และตรวจว่ารับข้อความจาก WAN ได้ด้วย

| อาการ | ตรวจตามลำดับ |
|---|---|
| ต่อ WAN ไม่ได้ | ตรวจ DNS จากเครือข่ายภายนอก พอร์ต TCP และปลายทาง TLS ที่ Router ส่งต่อ |
| Certificate error | ตรวจเวลาเครื่อง วันหมดอายุ CA และชื่อ DNS หรือ IP ใน Subject Alternative Name โดยคงการตรวจใบรับรองไว้ |
| ต่อได้แต่ไม่มีข้อมูล | ตรวจสิทธิ์อ่านและเขียน ตัวพิมพ์เล็กใหญ่ของ Topic และเริ่ม Subscribe ก่อนส่ง |
| เปิดอีกเครื่องแล้วเครื่องแรกหลุด | ตรวจ Client ID ซ้ำ และเปลี่ยนเฉพาะโปรไฟล์ใหม่ |

เก็บไฟล์ตั้งค่าและสำเนาสำรองของ MQTT Explorer ไว้เป็นส่วนตัว เพราะอาจมีรหัสผ่าน หลีกเลี่ยงการแสดงหน้าตั้งค่าจริงขณะอัดคลิป
