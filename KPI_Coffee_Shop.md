# KPI Framework for Coffee Shop Business

## Data Source
- **File**: coffee_sales_group1_realistic_1500rows.csv
- **Total Records**: 1,500 orders

## Data Fields
- order_id, order_date, day_of_week, hour, time_slot
- menu_item, category, hot_iced, size, qty
- unit_price_thb, discount_thb, net_sales_thb
- channel, payment_method, promo_flag, customer_type, add_on

---

## 1. มิติยอดขาย (Sales Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 1.1 | Total Revenue | รายได้รวมทั้งหมดจากการขายในช่วงเวลาที่กำหนด | ตัวเลขหลักแสนบาท ยิ่งสูงยิ่งดี | `SUM(net_sales_thb)` | net_sales_thb |
| 1.2 | Average Order Value (AOV) | มูลค่าเฉลี่ยต่อคำสั่งซื้อ | สูงขึ้น = ลูกค้าซื้อมากขึ้น/ราคาสูงขึ้น | `SUM(net_sales_thb) / COUNT(DISTINCT order_id)` | net_sales_thb, order_id |
| 1.3 | Total Orders | จำนวนคำสั่งซื้อทั้งหมด | จำนวนเพิ่มขึ้น = ปริมาณงานเพิ่ม | `COUNT(DISTINCT order_id)` | order_id |
| 1.4 | Items per Order | จำนวนรายการเฉลี่ยต่อคำสั่งซื้อ | สูงขึ้น = ลูกค้าซื้อหลายชิ้น | `SUM(qty) / COUNT(DISTINCT order_id)` | qty, order_id |
| 1.5 | Revenue Growth Rate | อัตราการเติบโตของยอดขาย | เปอร์เซ็นต์เพิ่มขึ้น vs ช่วงก่อน | `(ยอดขายปัจจุบัน - ยอดขายก่อน) / ยอดขายก่อน × 100` | net_sales_thb, order_date |

---

## 2. มิติ Productivity (ประสิทธิภาพการทำงาน)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 2.1 | Orders per Hour | จำนวนคำสั่งซื้อต่อชั่วโมง | วัดประสิทธิภาพการทำงานแต่ละชั่วโมง | `COUNT(order_id) / COUNT(DISTINCT hour)` | order_id, hour |
| 2.2 | Peak Hour Revenue | ยอดขายในชั่วโมงที่มียอดขายสูงสุด | ระบุชั่วโมงทำเงินสูงสุด | `MAX(SUM(net_sales_thb) GROUP BY hour)` | net_sales_thb, hour |
| 2.3 | Peak vs Off-Peak Ratio | อัตราส่วนยอดขาย Peak vs ปกติ | วัดการกระจายงาน | `ยอดขาย Peak / ยอดขาย Off-Peak` | net_sales_thb, time_slot |
| 2.4 | Morning Peak Performance | ยอดขายช่วงเช้า (Morning Peak) | ช่วงเช้าสำคัญต่อยอดขาย | `SUM(net_sales_thb) WHERE time_slot='Morning Peak'` | net_sales_thb, time_slot |
| 2.5 | Afternoon Peak Performance | ยอดขายช่วงบ่าย (Afternoon Peak) | ช่วงบ่ายมีศักยภาพเท่าไหร่ | `SUM(net_sales_thb) WHERE time_slot='Afternoon Peak'` | net_sales_thb, time_slot |
| 2.6 | Add-on Attachment Rate | อัตราการซื้อแบบเพิ่มเติม | วัดโอกาสขายเพิ่ม | `COUNT(add_on != 'None') / COUNT(order_id) × 100` | add_on, order_id |
| 2.7 | Most Popular Add-on | รายการเพิ่มที่นิยมที่สุด | วางแผนจัดโปรโมชัน | `COUNT(add_on) GROUP BY add_on` | add_on |

---

## 3. มิติผลิตภัณฑ์ (Product Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 3.1 | Category Revenue Share | สัดส่วนยอดขายตามหมวดหมู่ | หมวดไหนขายดีสุด | `SUM(net_sales_thb) GROUP BY category` | net_sales_thb, category |
| 3.2 | Category Order Count | จำนวนคำสั่งซื้อตามหมวดหมู่ | หมวดไหนมีคำสั่งซื้อมากที่สุด | `COUNT(order_id) GROUP BY category` | order_id, category |
| 3.3 | Top Selling Items | รายการขายดี Top 10 | วางแผนสินค้า/โปรโมชัน | `SUM(qty) GROUP BY menu_item` | menu_item, qty |
| 3.4 | Hot vs Iced Ratio | อัตราส่วนร้อน/เย็น | ปรับสต๊อกวัตถุดิบ | `COUNT(hot_iced='Hot') / COUNT(hot_iced='Iced')` | hot_iced |
| 3.5 | Hot Beverage Share | สัดส่วนเครื่องดื่มร้อน | ฤดูหนาวขายดี | `COUNT(hot_iced='Hot') / COUNT(hot_iced) × 100` | hot_iced |
| 3.6 | Iced Beverage Share | สัดส่วนเครื่องดื่มเย็น | ฤดูร้อนขายดี | `COUNT(hot_iced='Iced') / COUNT(hot_iced) × 100` | hot_iced |
| 3.7 | Size Mix | สัดส่วนขายตามขนาด | ขนาดไหนขายดีสุด | `COUNT(size) GROUP BY size` | size |
| 3.8 | Large Size Ratio | สัดส่วนขนาด Large | ลูกค้าเลือกขนาดใหญ่มากน้อยแค่ไหน | `COUNT(size='L') / COUNT(size) × 100` | size |
| 3.9 | Premium Product Ratio | สัดส่วนสินค้าระดับพรีเมียม | วัดความสามารถในการขายของแพง | `COUNT(price > 100) / Total × 100` | unit_price_thb |
| 3.10 | Average Price per Item | ราคาเฉลี่ยต่อรายการ | ระดับราคาโดยเฉลี่ย | `SUM(unit_price_thb) / SUM(qty)` | unit_price_thb, qty |

---

## 4. มิติช่องทางการขาย (Channel Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 4.1 | Channel Revenue Mix | สัดส่วนยอดขายตามช่องทาง | ช่องทางไหนทำเงินดีสุด | `SUM(net_sales_thb) GROUP BY channel` | net_sales_thb, channel |
| 4.2 | Channel Order Count | จำนวนคำสั่งซื้อตามช่องทาง | ช่องทางไหนมีปริมาณมากสุด | `COUNT(order_id) GROUP BY channel` | order_id, channel |
| 4.3 | Walk-in vs Delivery Ratio | อัตราส่วนลูกค้า Walk-in vs Delivery | วางแผนพื้นที่/จัดส่ง | `COUNT(Walk-in) / COUNT(Delivery)` | channel |
| 4.4 | Walk-in Revenue | ยอดขายจากลูกค้า Walk-in | ลูกค้าในร้าน | `SUM(net_sales_thb) WHERE channel='Walk-in'` | net_sales_thb, channel |
| 4.5 | Delivery Revenue | ยอดขายจาก Delivery ทั้งหมด | วัดการเติบโต Delivery | `SUM(net_sales_thb) WHERE channel LIKE '%Delivery%'` | net_sales_thb, channel |
| 4.6 | Grab/Delivery Revenue | ยอดขายจาก Grab | แพลตฟอร์ม Grab | `SUM(net_sales_thb) WHERE channel='Grab/Delivery'` | net_sales_thb, channel |
| 4.7 | Line Man/Delivery Revenue | ยอดขายจาก Line Man | แพลตฟอร์ม Line Man | `SUM(net_sales_thb) WHERE channel='Line Man/Delivery'` | net_sales_thb, channel |
| 4.8 | Average Order Value by Channel | AOV ตามช่องทาง | ช่องทางไหนมี AOV สูงสุด | `AVG(net_sales_thb) GROUP BY channel` | net_sales_thb, channel |

---

## 5. มิติการชำระเงิน (Payment Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 5.1 | Payment Method Mix | สัดส่วนตามวิธีชำระเงิน | วิธีไหนนิยมใช้ | `COUNT(payment_method) GROUP BY payment_method` | payment_method |
| 5.2 | QR/PromptPay Usage Rate | อัตราการใช้ QR Code | วิธีชำระเงินยอดนิยม | `COUNT(QR/PromptPay) / COUNT(order_id) × 100` | payment_method |
| 5.3 | Cash vs Digital Ratio | อัตราส่วนเงินสด vs ดิจิทัล | วางแผนการจัดการเงินสด | `COUNT(Cash) / COUNT(Digital)` | payment_method |
| 5.4 | Card Usage Rate | อัตราการใช้บัตร | ลูกค้ากลุ่มไหนใช้บัตร | `COUNT(Card) / COUNT(order_id) × 100` | payment_method |
| 5.5 | Average Order Value by Payment | AOV ตามวิธีชำระเงิน | วิธีไหนมียอดสูงสุด | `AVG(net_sales_thb) GROUP BY payment_method` | net_sales_thb, payment_method |

---

## 6. มิติลูกค้า (Customer Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 6.1 | New vs Returning Ratio | อัตราส่วนลูกค้าใหม่/เก่า | วัดการรักษาลูกค้า | `COUNT(New) / COUNT(Returning)` | customer_type |
| 6.2 | New Customer Count | จำนวนลูกค้าใหม่ | การขยายฐานลูกค้า | `COUNT(customer_type='New')` | customer_type |
| 6.3 | Returning Customer Count | จำนวนลูกค้าประจำ | ความภักดีลูกค้า | `COUNT(customer_type='Returning')` | customer_type |
| 6.4 | Customer Retention Rate | อัตราการกลับมาของลูกค้า | ยิ่งสูงยิ่งดี | `COUNT(Returning) / (COUNT(New) + COUNT(Returning)) × 100` | customer_type |
| 6.5 | New Customer Revenue | ยอดขายจากลูกค้าใหม่ | วัดการขยายฐานลูกค้า | `SUM(net_sales_thb) WHERE customer_type='New'` | net_sales_thb, customer_type |
| 6.6 | Returning Customer Revenue | ยอดขายจากลูกค้าประจำ | วัดความภักดีลูกค้า | `SUM(net_sales_thb) WHERE customer_type='Returning'` | net_sales_thb, customer_type |
| 6.7 | Average Order Value by Customer Type | AOV ตามประเภทลูกค้า | ลูกค้าเก่าซื้อมากกว่าไหม | `AVG(net_sales_thb) GROUP BY customer_type` | net_sales_thb, customer_type |
| 6.8 | First Time Buyers | ลูกค้าซื้อครั้งแรก | วัดการดึงดูดลูกค้าใหม่ | `COUNT(customer_type='New')` | customer_type |

---

## 7. มิติโปรโมชัน (Promotion Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 7.1 | Promo Redemption Rate | อัตราการใช้โปรโมชัน | วัดความน่าสนใจของโปรโมชัน | `SUM(promo_flag) / COUNT(order_id) × 100` | promo_flag, order_id |
| 7.2 | Total Discount Amount | มูลค่าส่วนลดรวม | ต้นทุนโปรโมชันทั้งหมด | `SUM(discount_thb)` | discount_thb |
| 7.3 | Average Discount per Order | ส่วนลดเฉลี่ยต่อคำสั่งซื้อ | โปรโมชันลดมากน้อยแค่ไหน | `SUM(discount_thb) / COUNT(promo_flag=1)` | discount_thb, promo_flag |
| 7.4 | Discount Impact | ผลกระทบจากส่วนลด | วัดว่าลดแล้วคุ้มไหม | `SUM(discount_thb) / SUM(net_sales_thb) × 100` | discount_thb, net_sales_thb |
| 7.5 | Promo Order AOV | AOV ของคำสั่งซื้อที่ใช้โปรโมชัน | โปรโมชันกระตุ้นยอดได้ไหม | `AVG(net_sales_thb) WHERE promo_flag=1` | net_sales_thb, promo_flag |
| 7.6 | Non-Promo Order AOV | AOV ของคำสั่งซื้อที่ไม่ใช้โปรโมชัน | เปรียบเทียบกับใช้โปรโมชัน | `AVG(net_sales_thb) WHERE promo_flag=0` | net_sales_thb, promo_flag |
| 7.7 | Promo Lift | ส่วนต่าง AOV จากโปรโมชัน | โปรโมชันช่วยเพิ่ม AOV หรือไม่ | `(Promo AOV - Non-Promo AOV) / Non-Promo AOV × 100` | net_sales_thb, promo_flag |

---

## 8. มิติเวลา (Time Performance)

| ลำดับ | ชื่อ KPI | คำอธิบาย KPI (สำหรับ CEO) | การแปลผลของ KPI | วิธีการคำนวณ | ข้อมูลที่ใช้ |
|:---:|----------|---------------------------|-----------------|--------------|---------------|
| 8.1 | Day of Week Performance | ยอดขายตามวันในสัปดาห์ | วันไหนขายดีสุด | `SUM(net_sales_thb) GROUP BY day_of_week` | net_sales_thb, day_of_week |
| 8.2 | Day of Week Order Count | จำนวนคำสั่งซื้อตามวัน | วันไหนมีคำสั่งซื้อมากสุด | `COUNT(order_id) GROUP BY day_of_week` | order_id, day_of_week |
| 8.3 | Best Selling Day | วันที่ขายดีที่สุด | วันทำเงินสูงสุด | `MAX(SUM(net_sales_thb) GROUP BY day_of_week)` | net_sales_thb, day_of_week |
| 8.4 | Weekend vs Weekday Ratio | อัตราส่วนวันหยุด/วันธรรมดา | วางแผนจำนวนพนักงาน | `ยอดขาย Weekend / ยอดขาย Weekday` | net_sales_thb, day_of_week |
| 8.5 | Weekend Revenue | ยอดขายวันหยุด (Sat-Sun) | วันหยุดทำเงินดีไหม | `SUM(net_sales_thb) WHERE day_of_week IN ('Sat','Sun')` | net_sales_thb, day_of_week |
| 8.6 | Weekday Revenue | ยอดขายวันธรรมดา | วันธรรมดาเป็นอย่างไร | `SUM(net_sales_thb) WHERE day_of_week NOT IN ('Sat','Sun')` | net_sales_thb, day_of_week |
| 8.7 | Time Slot Performance | ยอดขายตามช่วงเวลา | ช่วงไหนขายดีสุด | `SUM(net_sales_thb) GROUP BY time_slot` | net_sales_thb, time_slot |
| 8.8 | Morning Peak Share | สัดส่วนยอดขายช่วงเช้า | ช่วงเช้าสำคัญแค่ไหน | `SUM(Morning Peak) / Total × 100` | net_sales_thb, time_slot |
| 8.9 | Hourly Revenue Distribution | การกระจายยอดขายรายชั่วโมง | ชั่วโมงไหนทำเงิน | `SUM(net_sales_thb) GROUP BY hour` | net_sales_thb, hour |
| 8.10 | Peak Hours Identification | ชั่วโมงยอดนิยม | ชั่วโมงที่มีคำสั่งซื้อมากสุด | `COUNT(order_id) GROUP BY hour` | order_id, hour |

---

## Summary Dashboard

### Key Metrics Overview
| หมวด | KPI หลัก |
|------|----------|
| **ยอดขาย** | Total Revenue, AOV, Total Orders |
| **Productivity** | Orders per Hour, Peak vs Off-Peak Ratio |
| **ผลิตภัณฑ์** | Category Revenue Share, Top Selling Items |
| **ช่องทาง** | Walk-in vs Delivery Ratio |
| **ลูกค้า** | Customer Retention Rate, New vs Returning |
| **โปรโมชัน** | Promo Redemption Rate, Discount Impact |
| **เวลา** | Best Selling Day, Peak Hours |

---

*Generated for Coffee Shop Business Analysis*
