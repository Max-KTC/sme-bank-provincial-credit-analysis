# sme-bank-provincial-credit-analysis

วิเคราะห์สัดส่วนวงเงินสินเชื่อ (`%Credit Limited`) และสัดส่วนจำนวนบัญชี (`%Account`) ของ SME D Bank รายจังหวัดและรายภาค ข้อมูลเดือน ต.ค. 2569

## Files

| File | Description |
|---|---|
| `smedbank.ipynb` | Notebook วิเคราะห์ข้อมูลและทำกราฟ/แผนที่ |
| `smedbank_prov_y69m10.csv` | ข้อมูลรายจังหวัด 77 จังหวัด (encoding `cp874`) |
| `data/provinces.geojson` | ขอบเขต 77 จังหวัด |
| `data/reg_royin.geojson` | ขอบเขต 6 ภาค (แบ่งตามราชบัณฑิตยสถาน) |
| `requirements.txt` | Python packages ที่ใช้ |

ไฟล์ GeoJSON ได้มาจาก [chingchai/OpenGISData-Thailand](https://github.com/chingchai/OpenGISData-Thailand)

## Data

| Column | ความหมาย |
|---|---|
| `Business Province` | ชื่อจังหวัด (ภาษาไทย) |
| `%Credit Limited` | สัดส่วนวงเงินสินเชื่อของจังหวัดเทียบทั้งประเทศ (รวม ≈ 100) |
| `%Account` | สัดส่วนจำนวนบัญชีของจังหวัดเทียบทั้งประเทศ (รวม ≈ 100) |
| `MonthYear` | ปี พ.ศ. + เดือน เช่น `256910` = ต.ค. 2569 |

### Derived metrics

| Metric | สูตร | การอ่านค่า |
|---|---|---|
| `ticket_index` | `%Credit Limited / %Account` | วงเงินเฉลี่ยต่อบัญชีเทียบค่าเฉลี่ยประเทศ: มากกว่า 1 = วงเงินต่อบัญชีสูงกว่าค่าเฉลี่ย, น้อยกว่า 1 = ต่ำกว่าค่าเฉลี่ย |
| `gap_index` | `%Credit Limited - %Account` | ส่วนต่างของสัดส่วนวงเงินกับสัดส่วนบัญชี (หน่วย percentage point) |

ticket index รายภาคคำนวณจากผลรวมของภาค (`sum(%Credit) / sum(%Account)`) ไม่ได้ใช้ค่าเฉลี่ยของ ticket index รายจังหวัด

## Analysis

1. **Top 15 จังหวัด:** กราฟแท่งเรียงตาม `%Credit Limited` และตาม `ticket_index`
2. **แผนที่รายจังหวัด:** choropleth ของ `%Credit Limited` และ `ticket_index`
3. **แผนที่รายภาค:** รวมจังหวัดเป็น 6 ภาคโดยใช้คอลัมน์ `reg_royin`
4. **Bubble chart:** แกน x คือ `%Account`, แกน y คือ `ticket_index`, ขนาดฟองคือ `%Credit Limited` และสีบอกภาค

## Setup

ต้องใช้ Python 3.14

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

จากนั้นเปิด `smedbank.ipynb` แล้วเลือก kernel `.venv`

## Notes

- **Encoding:** ไฟล์ CSV ใช้ encoding ภาษาไทยแบบ Windows ต้องอ่านด้วย `pd.read_csv(..., encoding="cp874")`
- **วันที่:** `MonthYear` เป็นปี พ.ศ. ต้องลบ 543 ก่อนแปลงเป็น datetime
- **การจับคู่จังหวัด:** ใช้ชื่อภาษาไทย (`Business Province` กับ `pro_th` ใน GeoJSON) ตอนนี้ตรงกันครบ 77 จังหวัด ถ้าใช้ข้อมูลเดือนใหม่ ให้ตรวจว่าไม่มีจังหวัดที่จับคู่ไม่ได้ (ได้ค่า NaN หลัง merge)
- **ฟอนต์:** กราฟใช้ฟอนต์ `Tahoma` เพื่อให้แสดงภาษาไทยได้ (มีใน macOS อยู่แล้ว) ถ้าใช้เครื่องอื่นให้เปลี่ยนเป็นฟอนต์ไทยที่มีในเครื่อง เช่น `Sarabun`
- **สีแผนที่:** กรุงเทพฯ มีค่า `%Credit Limited` สูงกว่าจังหวัดอื่นมาก (11.6%) แผนที่รายจังหวัดจึงตั้ง `vmax=4` ไม่ให้จังหวัดอื่นเป็นสีอ่อนเกือบทั้งหมด
