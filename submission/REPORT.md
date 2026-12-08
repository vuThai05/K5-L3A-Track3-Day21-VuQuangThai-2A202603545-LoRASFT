# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Quang Thái · Máy: Colab T4 · Adapter: live, train trên Colab
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-VuQuangThai-2A202603545-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Thư mục Google Drive](https://drive.google.com/drive/folders/1neyDuLPObknM9i1rEv2ZQsrlgPnEnc8j?usp=sharing)

## 1 · Mask audit
Với chế độ decision, loss được tính trên lời gọi tool cuối cùng của assistant và token kết thúc; mẫu kiểm tra có 37/1194 token được giám sát. Context và kết quả từ tool không mang loss, tránh huấn luyện model tự tạo ra kết quả quan sát từ môi trường. Prompt khi suy luận là tiền tố của đoạn text dùng train trong mẫu kiểm tra.

## 2 · Train
Config: LoRA r=16, α=32, target all-linear, learning rate 2e-4, 1 epoch. Train 1040 dòng trong 12.1 phút; 3.1% token được giám sát, với 10,092,544 tham số được train.
Loss phản ánh mức độ khớp của model với token được giám sát trong dữ liệu train; loss không trực tiếp cho biết model có hoàn thành task hay không. Vì vậy, đánh giá trên dev được dùng để so sánh hiệu quả.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 9880 |
| adapted | zero | 0.90 | 3073 |
| regression: SQL | base → adapted | 0.20 → 0.25 | |

Trên 20 task tool được đánh giá, adapted đạt pass³ 0.90 so với 0.35 của base few-shot và dùng ít token hơn trên mỗi lượt giải được. Điểm regression SQL là 0.20 → 0.25.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.85 |

Các bản GGUF được kiểm tra trên cùng task IDs và có chat template. Q4_K_M giảm 0.05 pass³ so với trước export; f16 và Q8_0 đạt 1.00 trên mẫu này.

## 5 · Điều chúng tôi chưa chắc
Mỗi contract được đánh giá trên 20 task dev, mỗi task 3 lượt; mẫu nhỏ nên chưa đủ để khái quát kết quả.
