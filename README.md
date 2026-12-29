# FPV Wave Estimator V2

เว็บแอปคำนวณ **Fetch Length**, **Significant Wave Height (Hs)** และ **Maximum Wave Height (Hmax)** จากลม
สำหรับพื้นที่ติดตั้ง Floating Solar (FPV) ของ 5 อ่างเก็บน้ำ EGAT ตามวิธี USBR DS-13 (Ch.6 Freeboard, Sept 2012, App. B)

| รหัส | อ่างเก็บน้ำ |
|---|---|
| BB-PV | ภูมิพล |
| SNR-PV1 | ศรีนครินทร์ |
| VRK-PV1 | วชิราลงกรณ |
| UR-PV | อุบลรัตน์ |
| SRD-PV | สิรินธร |

## สิ่งที่เปลี่ยนจาก V1
V2 ต่อยอดจาก [WaveEstimator](https://github.com/apichat-k/WaveEstimator) (v7) โดยเปลี่ยนผังของ SNR-PV1 ผังของอ่างอื่นและวิธีคำนวณเหมือนเดิม

| SNR-PV1 | V1 | V2 |
|---|---|---|
| PV Array | 2 แบบให้เลือก: 1-in a row (22 แพ, 1.42 km²) / 2-in a row (21 แพ, 1.23 km²) | ผังเดียว 11 แพ, 1.17 km² |
| Project Boundary | เส้นเปิดฝั่งตลิ่ง | ปิดรูป, 2.81 km², เส้นรอบรูป 9.43 km |
| ไฟล์ | Boundary_SNR-PV1.kmz และ PV Array 2 ไฟล์ | SNR-PV1_New.kmz (จาก SNRPV1_Overall Plant Layout_Rev.4.dwg) |

- เปิดอ่างศรีนครินทร์แล้วเริ่มที่ขอบเหนือของแพ 2 ซึ่งเป็นจุดที่ Hs ของ PV Array สูงสุดที่ค่าตั้งต้น (2.00 m) แทนจุด F1
- จุด F1–F3 ยังเป็นจุดอ้างอิงจากไฟล์ Excel เดิม ไม่ได้ย้ายตามผังใหม่: F1 อยู่นอก Project Boundary ใหม่ราว 290 m และ F2 อยู่บนแพ 6
- แนว Wave Breaker ที่วาดใน V2 เก็บแยกจาก V1 แม้เปิดจากเว็บโดเมนเดียวกัน

## ใช้งาน
เปิด `FPV_Wave_Estimator.html` (หรือ `docs/index.html`) ในเบราว์เซอร์ได้เลย ไม่ต้องติดตั้งอะไร
ภาพดาวเทียม ปุ่ม Capture และการพิมพ์/ดาวน์โหลดรายงานทำงานเมื่อเปิดไฟล์นี้ในเบราว์เซอร์โดยตรง

## Build ใหม่จากซอร์ส
```
cd src
python3 build.py   # สร้าง FPV_Wave_Estimator.html (และ .artifact.html) ใน src/
cp FPV_Wave_Estimator.html ../docs/index.html && mv FPV_Wave_Estimator.html ..
```
- `app.head.html` – หน้าเว็บ/CSS · `core.js` – คำนวณ (UTM, ray casting, DS-13) · `app2.js` – UI/แผนที่/ตรวจแนวขอบ/รายงาน
- `shore.json` – แนวขอบอ่างจาก Hydro_aw.kmz · `projects.json` – Project Boundary / PV Array จาก KMZ

## หมายเหตุด้านข้อมูล
พื้นที่ผิวน้ำจากไฟล์ขอบอ่างเทียบกับค่าที่เผยแพร่: BB +1.6%, SNR −14.9%, VRK −5.4%, UR −1.5%, SRD −7.6%
(ศรีนครินทร์ควรใช้เส้นขอบที่ระดับน้ำออกแบบ) · ค่าลมตั้งต้นของ VRK/UR (140 km/h) ยังไม่มีแหล่งอ้างอิง ควรยืนยัน
ผลลัพธ์เป็นการประมาณเบื้องต้น ต้องผ่านการทบทวนโดยวิศวกรก่อนใช้ออกแบบ
