# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Sinh viên: Nguyễn Đức Khương Lam · MSSV: 2A202604020
Máy: Intel Core i5-13400F, RAM khoảng 23 GB trong WSL2, NVIDIA RTX 5060 Ti 16 GB.
Engine + phiên bản: llama.cpp b12977 (CUDA 12.8) · Model: Qwen3-8B · Ngày đo: 08/12/2026

## Khuyến nghị

[điền 2–3 câu: dùng engine nào, bản quant nào, mấy slot (-np); throughput hoặc goodput tại knee dưới SLO; bản đó qua gate hay không.]

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | [điền tên file] | `results/quant.json` |
| Số slot (-np) | [điền] | `results/sweep.json` |
| Knee dưới SLO (req/s) | [điền] | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ [điền] s · ITL ≤ [điền] ms | |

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

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` trước khi đo): [điền ba ngưỡng và một câu lý do]

[điền: bảng kích thước, tg t/s ± độ lệch, pp t/s, mean KLD, same-top %, điểm tiếng Việt, qua/trượt gate. Quant tăng tốc pha nào, không tăng tốc pha nào?]

![Quant ladder](../results/quant.svg)

## 4 · Knee

[điền: p95 TTFT theo rate cho từng -np, knee của từng đường, đổi lại ITL thế nào khi thêm slot.]

![Knee](../results/sweep.svg)

## Giới hạn

[điền: điều gì có thể làm số của bạn sai hoặc không áp dụng được ở nơi khác: máy đang chạy app khác, số lần lặp, model nhỏ hơn đề, tập văn bản KLD nhỏ, task tiếng Việt chỉ 30 câu…]

Sử dụng Codex (OpenAI) hỗ trợ tìm hiểu yêu cầu, chạy phép đo, kiểm tra kết quả và biên tập báo cáo. Kết quả được đối chiếu với dữ liệu do starter sinh và log server.
