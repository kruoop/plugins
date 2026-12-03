---
name: betterleaks-thai
description: Use to scan a repo, folder, git history or pasted text for leaked secrets with the Kruoop Thai fork of Betterleaks — catches Thai-service keys (LINE, Omise, 2C2P, GB Prime Pay, KBank, SCB, ThaiBulkSMS) and Thai-keyword secrets (รหัสผ่าน =, โทเคน:), plus an opt-in Thai PDPA mode for national IDs, bank accounts and mobile numbers. Use for สแกนหาคีย์หลุด, ตรวจ secret ก่อน push, ตรวจข้อมูลส่วนบุคคล PDPA ในโค้ด.
---

# betterleaks-thai — สแกนความลับและข้อมูลส่วนบุคคลไทยด้วย Betterleaks ฉบับภาษาไทย

fork: https://github.com/kruoop-th/betterleaks (branch `thai`)
ต้นฉบับ: [betterleaks/betterleaks](https://github.com/betterleaks/betterleaks) — MIT License, เครดิตผู้สร้างต้นฉบับ Zachary Rice และผู้ร่วมพัฒนา
รุ่นใหม่จากผู้สร้าง Gitleaks สแกนเร็วกว่ามาก ตรวจได้ว่าคีย์ยังใช้งานได้ไหม (`-v`) และสแกน GitHub/GitLab/container ได้

## ติดตั้ง (ครั้งแรก)

```sh
git clone -b thai https://github.com/kruoop-th/betterleaks.git ~/.local/src/betterleaks-thai
cd ~/.local/src/betterleaks-thai && go build -o betterleaks .   # ต้องมี Go ตาม go.mod
```

## ใช้งาน

```sh
T=~/.local/src/betterleaks-thai
$T/betterleaks fs <โฟลเดอร์> --redact                         # ไฟล์ปัจจุบัน
$T/betterleaks git <repo> --redact                                    # ประวัติ git ทั้งหมด
printf '%s' "$TEXT" | $T/betterleaks stdin --redact                   # ข้อความที่ผู้ใช้วางมา
$T/betterleaks fs <โฟลเดอร์> --redact -c $T/config/thai-pii.toml   # + โหมด PDPA
```

- รายงานเป็นไฟล์: เพิ่ม `-o report.json`
- โหมด PDPA (`config/thai-pii.toml`) ปิดเป็นค่าเริ่มต้น เปิดเฉพาะเมื่อผู้ใช้ขอตรวจข้อมูลส่วนบุคคล และ**ต้องใช้ `--redact` เสมอ**
- รายละเอียดกฎทั้งหมด: `README.th.md` ใน fork

## กฎสำคัญเวลาทำงาน

1. **ห้ามพิมพ์ค่าความลับลงแชต/รายงาน** ใช้ `--redact` ทุกครั้ง อ้างถึงด้วย rule ID + ไฟล์:บรรทัดเท่านั้น
2. สแกนไฟล์ `.env*` ได้ แต่ห้ามคัดลอกค่าออกมา
3. แยกผลเป็น 3 กลุ่มให้ผู้ใช้: (ก) คีย์จริงที่ต้อง rotate ทันที (ข) ค่าตัวอย่าง/ทดสอบ (ค) false positive
4. คีย์จริงที่หลุดใน git history: **rotate ที่ผู้ให้บริการก่อน** แล้วค่อยลบออกจากโค้ด การลบ commit อย่างเดียวไม่พอ
   - LINE: LINE Developers Console → channel → Reissue channel secret / access token
   - Omise: Dashboard → Keys → Roll keys
   - ธนาคาร/payment อื่น: ออกคีย์ใหม่ในพอร์ทัลของผู้ให้บริการ
5. ค่าที่ตั้งใจให้อยู่ (ตัวอย่างในเอกสาร/เทส) ใส่ `betterleaks:allow` ท้ายบรรทัด หรือใส่ fingerprint ใน `.betterleaksignore`

## สิ่งที่ fork นี้เพิ่ม

- กฎผู้ให้บริการไทย: `line-channel-secret`, `line-channel-access-token`, `line-notify-token`, `omise-secret-key`, `omise-public-key`, `2c2p-secret-key`, `gbprimepay-key`, `kbank-api-secret`, `scb-api-secret`, `thaibulksms-api-secret`
- `thai-generic-secret`: คำไทย (รหัสผ่าน, พาสเวิร์ด, คีย์, โทเคน/โทเค็น, ความลับ, ซีเคร็ต …) ตามด้วย `=` `:` `：` หรือ `คือ` — จับเฉพาะค่า ASCII ข้อความไทยจึงไม่ถูกนับเป็นความลับ
- PDPA (opt-in): `thai-national-id` (ตรวจ check digit), `thai-bank-account`, `thai-mobile-number`
- คำอธิบายกฎไทยในรายงานเป็นภาษาไทย (กฎเดิมของ upstream ยังเป็นภาษาอังกฤษ)
