# Đồ án Học máy cơ bản: Phân tích và dự đoán nhu cầu sử dụng xe đạp công cộng

- **Môn học:** Học máy cơ bản (Mã lớp: `2611COMP171201`)
- **Giảng viên hướng dẫn:** TS. Ngô Quốc Việt
- **Sinh viên thực hiện:**
  1. Nguyễn Mỹ Hạnh – `49.01.104.039`
  2. Nguyễn Hải Đăng – `49.01.104.031`
- **Bộ dữ liệu:** [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) (`data/hour.csv` – 17,379 dòng, 17 cột, giai đoạn 2011–2012 tại Washington D.C.).

---

## 1. Cấu trúc thư mục

```text
ml-bike-sharing/
├── data/
│   ├── hour.csv, day.csv, Readme.txt          # Dữ liệu gốc từ UCI
│   ├── hour_cleaned.csv                       # Dữ liệu sau làm sạch và tạo 24 đặc trưng
│   ├── X_train.csv, X_test.csv                # Tập đặc trưng chưa chuẩn hóa (80% Train / 20% Test)
│   ├── X_train_scaled.csv, X_test_scaled.csv  # Tập đặc trưng chuẩn hóa StandardScaler (fit trên Train)
│   ├── y_train.csv, y_test.csv                # Biến mục tiêu cnt gốc
│   └── y_train_capped.csv                     # Bản cắt trần IQR trên Train để kiểm chứng thực nghiệm
├── notebooks/
│   ├── step1_eda.ipynb                        # Kiểm tra chất lượng và khám phá dữ liệu (EDA)
│   ├── step2_prep.ipynb                       # Làm sạch, tạo đặc trưng và chuẩn hóa chống rò rỉ
│   └── step3_models.ipynb                     # Huấn luyện, tinh chỉnh và đánh giá các mô hình
├── output/                                    # Biểu đồ 300 DPI (.png) và bảng tổng hợp model_comparison.csv
├── report/
│   └── bao_cao_do_an_hoc_may.md               # Bản thảo nội dung báo cáo đồ án
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 2. Hướng dẫn cài đặt và chạy lại thực nghiệm

### Bước 1: Tạo và kích hoạt môi trường ảo Python
- **Windows (PowerShell):**
  ```powershell
  python -m venv venv
  .\venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### Bước 2: Cài đặt thư viện
```bash
pip install -r requirements.txt
```

### Bước 3: Chạy các Jupyter Notebook theo thứ tự
Mở thư mục dự án trong VS Code, chọn kernel `.\venv` và chạy lần lượt (`Run All`):
1. `notebooks/step1_eda.ipynb`: kiểm tra dữ liệu theo nguyên tắc *Know Your Data* và xuất các biểu đồ khám phá vào `output/`.
2. `notebooks/step2_prep.ipynb`: chia Train/Test trước các bước có học tham số, tạo 24 đặc trưng, chuẩn hóa và xuất các tệp CSV vào `data/`.
3. `notebooks/step3_models.ipynb`: chạy các thí nghiệm đối chứng, hồi quy (5-Fold CV + Grid Search), đánh giá chia theo thời gian, phân lớp nhu cầu Cao/Thấp và xuất `output/model_comparison.csv`.

---

## 3. Tóm tắt kết quả chính

- **Hồi quy (chia ngẫu nhiên 80/20):** Mô hình **XGBoost** đạt kết quả tốt nhất trong 9 cấu hình khảo sát với `RMSE = 38.27` xe/giờ, `MAE = 23.25` xe/giờ và `R² = 0.9538`.
- **Hồi quy (chia theo trình tự thời gian 80% đầu / 20% cuối):** **XGBoost** tiếp tục dẫn đầu với `RMSE = 70.83` xe/giờ và `R² = 0.8968`.
- **Phân lớp nhu cầu Cao/Thấp (ngưỡng trung vị tập Train = 143 xe/giờ):** **SVC (nhân RBF)** đạt kết quả cao nhất trong 6 mô hình phân lớp với `Accuracy = 94.36%`, `F1-score = 0.9421` và `ROC-AUC = 0.9874`.
