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
