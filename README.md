# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: Network Programming
เสนอ: อาจารย์ศิวกุล คุณสุข
จัดทำโดย: นายณฐกร รัมมะมนต์ รหัสนักศึกษา 6714951025

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

```text
my-network-concurrency-lab/
├── Multithreading/
│   ├── Multithreading.py
│   └── images/
│       └── result_mt.png
├── Asynchronous/
│   ├── Asynchronous.py
│   └── images/
│       └── result_async.png
├── .gitignore
└── README.md
```

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
```

### 2. การรันแบบฝึกหัดที่ 1 (Multithreading)
```bash
python Multithreading/Multithreading.py
```

### 3. การรันแบบฝึกหัดที่ 2 (Asynchronous)
```bash
python Asynchronous/Asynchronous.py
```

> ต้องเชื่อมต่ออินเทอร์เน็ต เพราะโปรแกรมดาวน์โหลดข้อมูลจากเว็บไซต์จริง

---

## 📸 ผลการทำงานและคำอธิบาย

### 🔴 แบบฝึกหัดที่ 1: Multithreading
เป็นการใช้ไลบรารี `threading` ในการเริ่มดาวน์โหลดหน้าเว็บต่างๆ พร้อมกันในเวลาเดียว โดยไม่ต้องรอให้อีกงานเสร็จสิ้นก่อน

**โค้ดที่ใช้ (`Multithreading/Multithreading.py`):**
```python
import threading
import requests

# ฟังก์ชันสำหรับดาวน์โหลดข้อมูลจาก URL
def fetch_url(url):
    print(f"Starting download: {url}")
    headers = {"User-Agent": "MyUserAgent"}
    response = requests.get(url, headers=headers)
    print(f"Finished download: {url}, Status Code: {response.status_code}")

# รายการ URL ที่ต้องการดาวน์โหลด
urls = [
    "https://www.rbru.ac.th",
    "https://www.ox.ac.uk/",
    "https://upload.wikimedia.org/wikipedia/commons/4/44/Porto_Covo_July_2013-30.jpg",
]

# สร้าง Threads สำหรับแต่ละ URL
threads = []
for url in urls:
    thread = threading.Thread(target=fetch_url, args=(url,))
    threads.append(thread)
    thread.start()  # เริ่มทำงานทันที ไม่รอ thread ก่อนหน้า

# รอให้ Threads ทั้งหมดทำงานเสร็จ
for thread in threads:
    thread.join()

print("All downloads completed.")
```

**ภาพผลลัพธ์การรัน:**
![ผลลัพธ์ Multithreading](./Multithreading/images/result_mt.png)

*คำอธิบายภาพ: จากภาพด้านบน จะสังเกตเห็นว่าการพิมพ์ข้อความ `Starting download` สำหรับทุก URL เกิดขึ้นไล่เลี่ยกันทันที ซึ่งแสดงให้เห็นว่า Threads ได้ทำหน้าที่ทำงานขนานกันไปพร้อมๆ กัน*

---

### 🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)
เป็นการพัฒนาแบบไม่ซิงโครนัส โดยการนำไลบรารี `asyncio` และ `aiohttp` เข้ามาช่วยจัดการงานที่ต้องรอข้อมูลเครือข่ายโดยใช้ทรัพยากรระบบน้อยกว่าการใช้ Thread

**โค้ดที่ใช้ (`Asynchronous/Asynchronous.py`):**
```python
import asyncio
import aiohttp

# ฟังก์ชันสำหรับดาวน์โหลดข้อมูลจาก URL
async def fetch_url(session, url):
    print(f"Starting download: {url}")
    async with session.get(url) as response:
        data = await response.text()
        print(f"Finished download: {url}, Status Code: {response.status}")

# ฟังก์ชันหลักสำหรับจัดการการทำงานพร้อมกัน
async def main():
    urls = [
        "https://www.yahoo.com/",
        "https://www.rbru.ac.th",
        "https://www.ox.ac.uk/",
    ]
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        await asyncio.gather(*tasks)  # รันทุกงานพร้อมกันและรอให้เสร็จทั้งหมด

# เรียกใช้งานโปรแกรม
asyncio.run(main())
```

**ภาพผลลัพธ์การรัน:**
![ผลลัพธ์ Asynchronous](./Asynchronous/images/result_async.png)

*คำอธิบายภาพ: โปรแกรมสามารถรันงานพร้อมกันได้โดยทำงานภายใต้ Event Loop ตัวเดียว ช่วยลดภาระการจัดสรรหน่วยความจำและ CPU ประสิทธิภาพสูงกว่าในการทำงานระดับที่ปริมาณ connection สูง*
