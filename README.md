# Maison POS — Streamlit App

App POS nhà hàng: xem menu, chụp/tải ảnh món ăn để **AI nhận diện** (model Keras bạn đã train) và tự tính tiền, kèm trang thống kê.

## 1. Cài đặt

```bash
pip install -r requirements.txt
```

## 2. Chạy app

Đặt file `model_nhan_dang_mon_an.keras` cùng thư mục với `app.py` (đã để sẵn), rồi chạy:

```bash
streamlit run app.py
```

App sẽ mở tại `http://localhost:8501`.

## 3. ⚠️ BẮT BUỘC kiểm tra trước khi dùng thật: `CLASS_NAMES`

Model của bạn có **11 lớp output** (Dense softmax 11). Trong `app.py`, danh sách `CLASS_NAMES` hiện đang là **tên giả định** theo thứ tự suy luận từ ảnh giao diện mẫu bạn gửi — **rất có thể không đúng thứ tự thật** mà bạn đã dùng lúc train.

Để sửa đúng:

1. Mở lại notebook/script lúc bạn train model.
2. Tìm dòng in ra `class_indices`, ví dụ:
   ```python
   print(train_generator.class_indices)
   # {'banh_mi': 0, 'bun_bo': 1, 'pho': 2, ...}
   ```
   (nếu dùng `image_dataset_from_directory`, dùng `train_ds.class_names`)
3. Sắp xếp lại `CLASS_NAMES` trong `app.py` theo đúng **index** đó (index 0 → vị trí đầu tiên trong list, v.v.)
4. Sửa luôn `MENU` (cùng index) cho khớp tên món, danh mục, giá, mô tả thật của bạn.

```python
CLASS_NAMES = [
    "ten_class_index_0",
    "ten_class_index_1",
    ...
]
MENU = [
    {"name": "...", "category": "Món chính", "price": 0.0, "desc": "..."},
    ...
]
```

Nếu sai thứ tự, app vẫn chạy bình thường (không lỗi) nhưng **tên món hiển thị sẽ sai** so với ảnh thật.

## 4. Cấu trúc 3 trang

- **Menu**: danh sách món, lọc theo danh mục, tìm kiếm.
- **Tính tiền**: tải lên 1 hoặc nhiều ảnh món ăn → bấm "Nhận diện món" → model dự đoán từng ảnh → liệt kê món + số lượng (gộp món trùng) → chỉnh số lượng / xoá / tính tổng → "Lưu hoá đơn" để đẩy vào dữ liệu thống kê.
- **Thống kê**: tự tính từ các hoá đơn đã lưu trong phiên làm việc (tổng lượt gọi, doanh thu, món bán chạy, biểu đồ hiệu suất từng món, theo danh mục, theo giờ, bảng xếp hạng).

> Lưu ý: dữ liệu thống kê hiện lưu trong `st.session_state` (bộ nhớ tạm của phiên Streamlit) — mất khi tắt/restart app. Nếu muốn lưu vĩnh viễn, cần nối thêm database (SQLite/Postgres) hoặc ghi ra file CSV — có thể bổ sung thêm nếu bạn cần.

## 5. Tiền xử lý ảnh

Model của bạn dùng base **EfficientNetB0** với các lớp `Rescaling`/`Normalization` **đã tích hợp sẵn bên trong kiến trúc**, nên app truyền ảnh **pixel gốc 0–255** (resize về 224×224, không tự chia /255). Nếu bạn train với cách tiền xử lý khác, cần sửa hàm `predict_dish()` trong `app.py` cho khớp.
