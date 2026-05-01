# DATATHON 2026 - Dự Đoán Doanh Số Bán Hàng & Phân Tích Hành Vi Người Dùng

Một dự án phân tích dữ liệu và xây dựng mô hình dự báo doanh số cho cuộc thi **DATATHON 2026**.

---

## 📋 Mục Đích

Dự án này tập trung vào:
- **Dự báo doanh số bán hàng** dựa trên dữ liệu lịch sử
- **Phân tích hành vi người dùng** (traffic, orders, returns)
- **Tối ưu hóa chiến lược marketing** (khuyến mãi, payment methods)
- **Phân tích chất lượng dữ liệu** và xử lý các vấn đề liên quan

---

## 📊 Dữ Liệu

### Các File Dữ Liệu Chính:
- `sales.csv` - Doanh số bán hàng theo ngày
- `orders.csv` - Chi tiết đơn hàng
- `order_items.csv` - Các sản phẩm trong đơn hàng
- `products.csv` - Thông tin sản phẩm
- `customers.csv` - Thông tin khách hàng
- `promotions.csv` - Thông tin khuyến mãi
- `web_traffic.csv` - Lưu lượng truy cập website
- `returns.csv` - Dữ liệu trả hàng
- `shipments.csv` - Thông tin vận chuyển
- `payments.csv` - Chi tiết thanh toán

### Khoảng Dữ Liệu:
- **Training**: `2021-01-01` → `2023-12-31` (714,669 order items)
- **Test**: `2024-01-01` → `2024-12-31`




## 🔧 Cài Đặt & Chạy

### Yêu Cầu:
- Python 3.7+
- pandas, numpy, matplotlib, seaborn
- lightgbm, scikit-learn
- plotly (cho biểu đồ tương tác)

### Cài Đặt Thư Viện:
```bash
pip install pandas numpy matplotlib lightgbm scikit-learn shap plotly
```

### Chạy Notebook:
```bash
jupyter notebook datathon_2026/datathon.ipynb
```

---

## 📈 Các Phương Pháp Chính

1. **Baseline Seasonal Model** - Sử dụng mô hình mùa vụ làm feature
2. **LightGBM Regression** - Xây dựng mô hình dự báo
3. **Time Series Analysis** - Phân tích xu hướng và tính mùa vụ
4. **Feature Engineering** - Tạo các feature từ traffic, promo, orders
5. **Cross-Validation** - Sử dụng TimeSeriesSplit để đánh giá
6. **SHAP Analysis** - Giải thích sự đóng góp của các feature

---

## 📊 Kết Quả Chính

- **Training R² Score:** ~0.92 (phụ thuộc vào mô hình)
- **MAE & RMSE:** Được tính toán trên validation set
- **Key Features:** Seasonal baseline, web traffic, promotional activities

---

## 👤 Tác Giả

**Trương Lê Chương** (TLChuong14104)

---

## 📄 Giấy Phép

Dự án này được tạo cho mục đích học tập trong cuộc thi DATATHON 2026.

---

## 🔗 Liên Kết

- GitHub Repository: [DATATHON-2026---Vongloai](https://github.com/TLChuong14104/DATATHON-2026---Vongloai)
- Datathon 2026 Official: [DATATHON_2026.md](DATATHON_2026.md)

---

## 📝 Ghi Chú

- Dự án sử dụng dữ liệu từ Kaggle competition
- Tất cả phân tích được thực hiện trong Jupyter Notebook
- Các biểu đồ và kết quả được lưu trong các thư mục EDA
