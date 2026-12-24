# บทที่ 6: การพัฒนาโปรแกรมฝั่งลูกข่าย

**ชื่อ-นามสกุล:** Sureerat Yencham  
**รหัสนักศึกษา:** 6814951029

---

## Lab 1: เว็บไซต์ขายรถยนต์

**โมเดล AI:** ไม่ใช้

**การทำงาน:** `cars.html` ใช้ `fetch()` อ่านข้อมูลรถจาก `cars.json` แล้วสร้างการ์ดแสดงรูป ชื่อ รายละเอียด และราคา

**วิธีรัน:**
```bash
python -m http.server 8000
```
เปิด http://localhost:8000/cars.html

**ผลการทำงาน:**

![Lab 1](lab1.png)

---

## Lab 2: จำแนกรูปภาพด้วย TensorFlow.js

**โมเดล AI:** [MobileNet V2](https://tfhub.dev/google/tfjs-model/imagenet/mobilenet_v2_100_224/classification/3/default/1)

**การทำงาน:** อัปโหลดรูป ปรับขนาดเป็น 224×224 แล้วให้โมเดลทายประเภทของภาพ พร้อมแสดงค่าความมั่นใจ

**วิธีรัน:** (ต้องต่ออินเทอร์เน็ต)
```bash
python -m http.server 8000
```
เปิด http://localhost:8000/mobilenet.html แล้วเลือกรูป

**ผลการทำงาน:**

![Lab 2](lab2.png)

---

## Lab 3: ตรวจจับเครื่องแต่งกายด้วย YOLOS

**โมเดล AI:** [valentinafeve/yolos-fashionpedia](https://huggingface.co/valentinafeve/yolos-fashionpedia)

**การทำงาน:** อัปโหลดรูป ให้โมเดลตรวจจับเสื้อผ้าและเครื่องแต่งกาย แล้ววาดกรอบพร้อมชื่อและค่าความมั่นใจ

**วิธีรัน:** เนื่องจากเครื่องไม่มีกล้อง จึงใช้รูปภาพแทนและรันบน Google Colab
1. สร้าง Notebook ใหม่ที่ https://colab.research.google.com
2. วางโค้ดจาก `fashion.py` ในเซลล์แล้วกดรัน
3. อัปโหลดรูป เช่น `test.jpg`

**ผลการทำงาน:**

![Lab 3](lab3.png)
