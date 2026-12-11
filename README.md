# Nghiên cứu và triển khai mô hình NeuMF trên dữ liệu MovieLens-1M

Báo cáo và mã nguồn thực nghiệm cuối kỳ học phần **Hệ khuyến nghị** (Mã đề tài: **B3**).

- **Sinh viên thực hiện:** Trần Văn Tỉnh — MSSV: `23174600130` (Lớp `DHKL17A3HN`)
- **Giảng viên hướng dẫn:** Trần Bảo Trung
- **Đơn vị:** Khoa Khoa học Ứng dụng — Trường Đại học Kinh tế - Kỹ thuật Công nghiệp (UNETI)
- **Google Colab:** [Mở NeuMF_v4_1.ipynb trên Colab](https://colab.research.google.com/drive/1935S0S4nfXFJW6xI71OjBgNuFtor-LfG)
- **Dữ liệu gốc:** [MovieLens-1M (GroupLens Research)](https://files.grouplens.org/datasets/movielens/ml-1m.zip)

---

## 1. Cấu trúc kho lưu trữ

| Tệp | Mô tả |
| --- | --- |
| `NeuMF_v4_1.ipynb` | Toàn bộ mã nguồn thực nghiệm (EDA, 9 mô hình chuẩn, lưới 12 cấu hình Validation, đánh giá toàn kho 3.706 phim, Bootstrap 95% CI, đa hạt giống). Đã lưu sẵn đầy đủ kết quả chạy. |
| `BaoCaoHoanChinhHeKhuyenNghiNeuMF23174600130.pdf` | Báo cáo hoàn chỉnh bản nộp (38 trang). |
| `BaoCaoHoanChinhHeKhuyenNghiNeuMF23174600130.docx` | Tệp Word nguồn của báo cáo. |

---

## 2. Môi trường & Hướng dẫn chạy lại

- **Môi trường:** Python 3.x, PyTorch `2.14.1+cu130`, NumPy, Pandas, SciPy, Matplotlib, Seaborn.
- **Phần cứng thực nghiệm:** Google Colab GPU `NVIDIA A100-SXM4-80GB` (khối thí nghiệm chính) và `NVIDIA L4` (`Cell 37–39`).
- **Dữ liệu:** Notebook tự động tìm `ml-1m.zip` cục bộ hoặc tải trực tiếp từ GroupLens nếu chưa có.

### Cách chạy trên Google Colab
1. Mở link Colab ở trên, chọn **Runtime → Change runtime type → GPU** (`A100` hoặc `L4`).
2. **Xem nhanh kết quả:** Toàn bộ output của các cell (`Cell 1` đến `Cell 39`) đã được lưu trực tiếp trong `NeuMF_v4_1.ipynb`.
3. **Chạy lại toàn bộ:** Chọn **Runtime → Run all** (lưu ý: toàn bộ 78 cấu hình gồm lưới và đa hạt giống tốn khoảng 7,5 giờ tổng cộng trên A100 + L4; riêng 9 mô hình chuẩn + `NeuMF-tuned` chạy nhanh hơn nhiều nếu tắt các cờ mở rộng).

---

## 3. Tóm tắt kết quả chính trên MovieLens-1M (`seed = 42`)

| Mô hình | Test 100 ứng viên (HR@10 / NDCG@10) | Toàn kho 3.706 phim (HR@10 / NDCG@10) |
| --- | --- | --- |
| **ItemPop** (ngưỡng sàn) | 0,4591 / 0,2514 | 0,0369 / 0,0180 |
| **Item-CF Jaccard (`k = 50`)** | 0,6606 / 0,3891 | 0,0675 / 0,0327 |
| **MF-SGD (`d = 32`)** | 0,6601 / 0,3944 | 0,0742 / 0,0375 |
| **NeuMF (from scratch, `d = 32`)** | 0,5806 / 0,3202 | 0,0356 / 0,0165 |
| **NeuMF (tinh chỉnh Val, `d = 64, ρ = 6, lr = 0,0005`)** | **0,6444 / 0,3697** | **0,0593 / 0,0283** |
| **NeuMF (pretrained, `d = 32, ρ = 4`)** | 0,6457 / 0,3716 | 0,0609 / 0,0307 |
| **MF-SGD (`d = 128, ρ = 6`)** | 0,6796 / 0,4072 | **0,0805 / 0,0398** |
| **NeuMF (pretrained, `d = 128, ρ = 4`)** | 0,6945 / 0,4152 | 0,0780 / 0,0385 |
| **NeuMF (pretrained, `d = 128, ρ = 6`)** | **0,6975** / 0,4140 | 0,0748 / 0,0375 |
