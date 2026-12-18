# Chapter 6 Homework: Depth Estimation บนเว็บเบราว์เซอร์

ชื่อ: พชรพล เพ็ชรเมืองทอง<br>
รหัสนักศึกษา: 6814951011

## โมเดลที่ใช้

Depth Anything V2 (Small) - https://huggingface.co/onnx-community/depth-anything-v2-small

รันในเบราว์เซอร์ด้วย Transformers.js (https://huggingface.co/docs/transformers.js) ต่อยอดจากแบบฝึกหัดที่ 2 ที่ใช้ TensorFlow.js + MobileNet

## การทำงาน

แอปรับรูปภาพแล้วประมาณว่าแต่ละจุดในภาพอยู่ใกล้หรือไกลจากกล้องแค่ไหน (monocular depth estimation) ไม่ต้องใช้ API ทุกอย่างประมวลผลในเครื่อง

1. เปิดหน้าเว็บ แล้วโหลดโมเดลจาก Hugging Face (ครั้งแรกโหลดนานหน่อย ครั้งต่อไปใช้ cache)
2. เลือกรูปภาพจากเครื่อง หรือกดปุ่ม "ใช้รูปตัวอย่าง"
3. ส่งภาพเข้าโมเดล ได้ค่าความลึก 0-255 ของทุก pixel (มาก = ใกล้)
4. แปลงค่าความลึกเป็นสี (ไกล = ม่วงเข้ม, ใกล้ = เหลือง) แล้ววาดลง canvas คู่กับภาพต้นฉบับ
5. แสดงขนาดภาพ เวลาประมวลผล ค่าความลึกเฉลี่ย และส่วนของภาพ (ซ้ายบน/ขวาบน/ซ้ายล่าง/ขวาล่าง) ที่อยู่ใกล้กล้องที่สุด

## วิธีรัน

ต้องเปิดผ่าน local server (เปิดไฟล์ตรงๆ จะติด CORS)

```bash
cd Chapter6
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m http.server 8000
```

เปิด http://localhost:8000/index.html ใน Chrome หรือ Edge

## ผลการทำงาน

![result](./images/result.png)

---

# แบบฝึกหัด

ทุกแบบฝึกหัดอยู่ในโฟลเดอร์นี้ ใช้ venv เดียวกับด้านบน

## แบบฝึกหัดที่ 1: เว็บไซต์ขายรถยนต์

ไฟล์: `cars.html`, `cars.json`

หน้าเว็บดึงข้อมูลรถจาก `cars.json` ด้วย `fetch()` แล้วสร้างการ์ดของรถแต่ละคัน (รูป ชื่อ รายละเอียด ราคา) ลงใน HTML

ที่แก้จากตัวอย่าง: ลิงก์รูป Honda Accord และ Ford F-150 เดิมเปิดไม่ได้แล้ว เลยเปลี่ยนเป็นรูปจาก Wikimedia Commons

วิธีรัน:

```bash
cd Chapter6
python -m http.server 8000
```

เปิด http://localhost:8000/cars.html

![ex1](./images/ex1_cars.jpg)

## แบบฝึกหัดที่ 2: จำแนกภาพด้วย TensorFlow.js (MobileNet)

ไฟล์: `mobilenet.html`

โมเดล: MobileNet V2 จาก TensorFlow Hub (https://www.tensorflow.org/js/models)

1. โหลดโมเดล MobileNet V2 ด้วย TensorFlow.js
2. เลือกรูปภาพจากเครื่อง
3. ย่อภาพเป็น 224x224 แล้วส่งเข้าโมเดล
4. แสดงชื่อคลาสที่มั่นใจที่สุดพร้อมเปอร์เซ็นต์

ที่แก้จากตัวอย่าง:
- โมเดลมี 1001 คลาส (คลาส 0 คือ background) ส่วนไฟล์ label มี 1000 คลาส เลยต้องลบ index ลง 1 ไม่งั้นชื่อคลาสจะเลื่อนไปหนึ่งตัว
- ผลลัพธ์ของโมเดลเป็น logits เลยใส่ softmax ก่อน ไม่งั้นเปอร์เซ็นต์จะเกิน 100

วิธีรัน: เปิด local server เหมือนแบบฝึกหัดที่ 1 แล้วเปิด http://localhost:8000/mobilenet.html

![ex2](./images/ex2_mobilenet.jpg)

## แบบฝึกหัดที่ 3: ตรวจจับเสื้อผ้าด้วย YOLOS (Fashionpedia)

ไฟล์: `fashion.py`

โมเดล: yolos-fashionpedia - https://huggingface.co/valentinafeve/yolos-fashionpedia

1. โหลดโมเดลและ processor จาก Hugging Face
2. เปิดกล้องด้วย OpenCV
3. ส่งแต่ละเฟรมเข้าโมเดล เก็บเฉพาะผลที่ score มากกว่า 0.7
4. วาดกรอบและชื่อคลาส (เช่น shirt, pants, shoe) ลงบนภาพ
5. กด `q` เพื่อออก

วิธีรัน:

```bash
cd Chapter6
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python fashion.py
```

ครั้งแรกจะดาวน์โหลดโมเดลจาก Hugging Face ต้องมีกล้องต่อกับเครื่อง
