# Landing / Portal — Projects Layer (code repo: mapping อย่างเดียว)

> repo โค้ดล้วน ไม่สร้างโฟลเดอร์ Layers เพิ่ม (กันรก git) ใช้ mapping นี้แทน

| Layer | อยู่ที่ไหน |
|---|---|
| Inputs | issues / requirements / `README.md` |
| Process | โค้ด (`index.html`/`app/`/`server.py`) + branch ระหว่างทำ |
| Outputs | deploy (Cloudflare / Docker) + `Dockerfile`, `_headers`, `_redirects` |
| Feedback | issues + log production |

## กฎ
- เอกสาร ops ที่ไม่ใช่โค้ด (manual, UAT) เก็บใน `T.C.Com/wiki/projects/` ไม่ใช่ใน repo นี้
