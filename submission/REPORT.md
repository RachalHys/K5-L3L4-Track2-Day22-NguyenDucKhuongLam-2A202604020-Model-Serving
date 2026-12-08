# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Sinh viên: Nguyễn Đức Khương Lam · MSSV: 2A202604020
Máy: Intel Core i5-13400F, RAM khoảng 23 GB trong WSL2, NVIDIA RTX 5060 Ti 16 GB.
Engine + phiên bản: llama.cpp b12977 (CUDA 12.8) · Model: Qwen3-8B · Ngày đo: 08/12/2026

## Khuyến nghị

Khuyến nghị dùng llama.cpp b12977 với **Qwen3-8B-Q4_K_M**, **4 slot**, đặt phần system và tool cố định ở đầu prompt. Với SLO bên dưới, knee đạt **3.06 req/s**, goodput tại knee **2.44 req/s**. Q4_K_M qua gate KLD và gate tiếng Việt.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-8B-Q4_K_M | `results/quant.json` |
| Số slot (-np) | 4 | `results/sweep.json` |
| Knee dưới SLO (req/s) | 3.06 | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | |

## 1 · KV calculator

Bộ tính đọc cấu hình model theo công thức: byte/token = 2 × số layer × số KV head × head_dim × byte mỗi phần tử. Với KV f16, mỗi phần tử chiếm 2 byte.

| Config Qwen3 | Byte/token với KV f16 |
|---|---:|
| 0.6B, 1.7B | 114.688 |
| 4B, 8B | 147.456 |
| 14B | 163.840 |

Đối chiếu Qwen3-8B ở context 4.096 token cho kết quả:

| Kiểu KV | Tính toán (MiB) | Server (MiB) | Chênh lệch |
|---|---:|---:|---:|
| f16 | 576 | 576 | 0% |
| q8_0 | 306 | 306 | 0% |

Cả hai kiểu đều khớp số server cấp phát, đạt mức chênh lệch không quá 2%. KV q8_0 giảm khoảng 47% bộ nhớ so với f16. Công thức áp dụng cho attention chuẩn của Qwen3; hàm từ chối model hybrid và MLA. [Kết quả KV](../results/kv.json).

## 2 · Thứ tự prompt

Dự đoán trước khi đo: A có TTFT thấp hơn B; bật reuse 256 không giúp B dùng lại phần prompt cố định.

Bảng ghi trung vị của 20 lượt mỗi biến thể, một slot, không tính lượt warm-up:

| Bố cục | TTFT trung vị (ms) | Token từ cache | Token tính lại |
|---|---:|---:|---:|
| A · reuse 0 | 27 | 2990 | 42,5 |
| B · reuse 0 | 952 | 14 | 3018,5 |
| B · reuse 256 | 935 | 14 | 3018,5 |

B chậm hơn A khoảng 35 lần, phù hợp với dự đoán. A giữ khối system và tool ở đầu nên dùng lại gần hết prompt. Với B, token giờ thay đổi ở đầu khiến phần sau phải tính lại. Reuse 256 vẫn chỉ dùng lại 14 token: cơ chế này bỏ qua đoạn thừa trong cache, không bỏ qua token mới đã thay đổi trong prompt. [Kết quả prompt](../results/prompt_order.json).

Thử thêm việc bỏ ghi chú ở đầu prompt: reuse 256 giảm TTFT từ 942 xuống 207 ms và chỉ tính lại 1 token. Reuse có tác dụng khi cắt bớt một đoạn, khác với việc thay token giờ ở B. [Thử cắt prompt](../results/extensions/trim_demo.json).

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng ghi trước khi đo: mean KLD ≤ 0,05; trùng token đầu ≥ 90%; tụt điểm tiếng Việt ≤ 5 điểm phần trăm so với Q8_0. Mức này ưu tiên giữ chất lượng gần bản lớn nhất, chấp nhận tối đa một câu sai thêm trong bộ 30 câu.

Đo prefill pp512 và decode tg128, mỗi phép đo lặp 5 lần; bảng ghi trung bình ± độ lệch chuẩn.

| Bản Qwen3-8B | GiB | Decode (token/s) | Prefill (token/s) |
|---|---:|---:|---:|
| Q4_K_M | 4.68 | 91.8 ± 0.2 | 4253 ± 138 |
| Q8_0 | 8.11 | 56.7 ± 0.7 | 4564 ± 153 |

Base logits tự tính từ Qwen3-8B BF16 trên văn bản LogiX của lab, 8 chunk × 512 token; nguồn model và lệnh tạo ở [hướng dẫn chạy](../docs/SETUP.md). Điểm tiếng Việt so với Q8_0, bản lớn nhất trong hai bản đo.

| Bản | Mean KLD | Trùng token đầu (%) | Tỉ lệ PPL | Tiếng Việt | Gate |
|---|---:|---:|---:|---:|---|
| Q4_K_M | 0.01264 | 90.93 | 1.014 | 24/30 | Qua |
| Q8_0 | 0.00059 | 96.62 | 1.002 | 23/30 | Qua |

Q4_K_M nhanh hơn khoảng 62% ở decode, còn prefill thấp hơn khoảng 7% so với Q8_0. Quant giúp tăng tốc decode trong lượt đo này, không tăng tốc prefill. Cả hai qua gate; chọn Q4_K_M để đo tải vì decode nhanh hơn và dùng ít bộ nhớ hơn. Q4 đúng thêm một câu tiếng Việt, nhưng chênh một câu trên bộ nhỏ chưa đủ để xem là tốt hơn về chất lượng. [Kết quả quant](../results/quant.json).

![Quant ladder](../results/quant.svg)

## 4 · Knee

SLO ghi trước khi đo: TTFT p95 ≤ 2 s và ITL ≤ 100 ms. Dùng tải open-loop Poisson, 20 request mỗi mức, cùng chuỗi đến với seed 22 và cùng bộ prompt. Mỗi request sinh 32 token; các slot đều được warm-up trước, mỗi slot có context 4.096 token.

| Slot | Knee (req/s) | TTFT p95 tại knee (s) | ITL trung vị tại knee (ms) | Goodput tại knee (req/s) |
|---|---:|---:|---:|---:|
| 1 | 2.45 | 1.23 | 12 | 2.07 |
| 2 | 2.45 | 1.19 | 18 | 2.04 |
| 4 | 3.06 | 1.49 | 17 | 2.44 |
| 8 (mở rộng) | 3.06 | 1.01 | 53 | 2.58 |

Bốn và tám slot cùng đạt knee cao nhất; chọn bốn slot vì ITL thấp hơn và cần ít bộ nhớ KV hơn. So với một slot, knee tăng nhưng ITL trung vị cũng tăng từ 12 lên 17 ms; hai slot không cải thiện knee. Tại mức 3.67 req/s của bốn slot, TTFT p95 lên 2.04 s và hàng chờ tăng, nên mức này bị loại. ITL p95 ở các knee đều dưới 100 ms. [Kết quả tải](../results/sweep.json). Thử 8 slot dùng cùng các mức tải và seed; knee dừng ở lần vượt SLO đầu tiên, không chọn lại một điểm tốt hơn ở phía sau. [Kết quả 8 slot](../results/extensions/sweep_8slots.json).

![Knee](../results/sweep.svg)

## Giới hạn

Bảng tải dùng một máy, một lượt đo cho mỗi cấu hình và 20 request mỗi mức; p95 và knee có thể dao động giữa các lượt. Tải dùng prefix chung đã warm-up, nên dịch vụ có nhiều prompt khác nhau có thể chậm hơn. Bộ KLD chỉ có 8 chunk, task tiếng Việt chỉ 30 câu; chưa kiểm tra context dài. Kết quả phản ánh cấu hình và điều kiện đo của máy này.

Sử dụng Codex (OpenAI) hỗ trợ tìm hiểu yêu cầu, chạy phép đo, kiểm tra kết quả và biên tập báo cáo. Kết quả được đối chiếu với dữ liệu do starter sinh và log server.
