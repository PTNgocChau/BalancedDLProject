# Balanced Deep Learning Project

## Giới thiệu
Dự án tập trung nghiên cứu và đánh giá các phương pháp cân bằng dữ liệu trong bài toán phân loại ảnh sử dụng Deep Learning.

Trong thực tế, dữ liệu thường bị mất cân bằng giữa các lớp (imbalanced dataset), khiến mô hình học thiên lệch về lớp chiếm đa số và làm giảm hiệu quả dự đoán đối với lớp thiểu số.

Dự án này sẽ thử nghiệm và so sánh nhiều kỹ thuật xử lý mất cân bằng dữ liệu nhằm cải thiện hiệu suất mô hình.

---

# Mục tiêu
- Xây dựng mô hình phân loại ảnh bằng Deep Learning
- Phân tích ảnh hưởng của dữ liệu mất cân bằng
- So sánh các phương pháp cân bằng dữ liệu
- Đánh giá hiệu quả bằng nhiều metrics khác nhau

---

# Các phương pháp được nghiên cứu

## Data-Level Methods
- Random Oversampling
- Random Undersampling
- Data Augmentation
- SMOTE
- ADASYN

## Algorithm-Level Methods
- Class Weight
- Focal Loss

## Hybrid Methods
- Augmentation + Focal Loss
- SMOTE + Class Weight

---

# Công nghệ sử dụng
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

# Cấu trúc dự án

```text
BalancedDLProject/
│
├── dataset/
├── notebooks/
├── models/
├── results/
├── utils/
├── README.md
└── requirements.txt
```

---

# Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

---

# Kết quả mong đợi
- Cải thiện khả năng nhận diện lớp thiểu số
- Giảm bias của mô hình
- So sánh ưu và nhược điểm của từng phương pháp cân bằng dữ liệu

---

# Author
Ngọc Châu
