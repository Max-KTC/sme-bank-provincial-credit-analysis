# sme-bank-provincial-credit-analysis

วิเคราะห์สัดส่วนวงเงินสินเชื่อ (`%Credit Limited`) และจำนวนบัญชี (`%Account`) รายจังหวัด ประจำเดือน ต.ค. 2569

## Files

| File | Description |
|---|---|
| `smedbank.ipynb` | Notebook วิเคราะห์ข้อมูลและทำกราฟ |
| `smedbank_prov_y69m10.csv` | ข้อมูลรายจังหวัด 77 จังหวัด (encoding `cp874`) |
| `data/provinces.geojson` | ขอบเขตจังหวัด จาก [chingchai/OpenGISData-Thailand](https://github.com/chingchai/OpenGISData-Thailand) |
| `data/reg_royin.geojson` | ขอบเขต 6 ภาค (ราชบัณฑิตยสถาน) จาก repo เดียวกัน |
| `requirements.txt` | Python packages ที่ใช้ |

## Setup

ต้องใช้ Python 3.14

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

จากนั้นเปิด `smedbank.ipynb` แล้วเลือก kernel `.venv`

## Notes

- ไฟล์ CSV ใช้ encoding ภาษาไทยแบบ Windows ต้องอ่านด้วย `pd.read_csv(..., encoding="cp874")`
- `MonthYear` เป็นปี พ.ศ. + เดือน (เช่น `256910`) ต้องลบ 543 ก่อนแปลงเป็น datetime
- กราฟใช้ฟอนต์ `Tahoma` เพื่อให้แสดงภาษาไทยได้
