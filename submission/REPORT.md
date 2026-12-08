# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Sinh viên: Nguyễn Đức Khương Lam · MSSV: 2A202604020
Máy: Intel Core i5-13400F, RAM khoảng 23 GB trong WSL2, NVIDIA RTX 5060 Ti 16 GB.
Engine + phiên bản: llama.cpp b12977 (CUDA 12.8) · Model: Qwen3-8B · Ngày đo: [điền]

## Khuyến nghị

[điền 2–3 câu: dùng engine nào, bản quant nào, mấy slot (-np); throughput hoặc goodput tại knee dưới SLO; bản đó qua gate hay không.]

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | [điền tên file] | `results/quant.json` |
| Số slot (-np) | [điền] | `results/sweep.json` |
| Knee dưới SLO (req/s) | [điền] | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ [điền] s · ITL ≤ [điền] ms | |

## 1 · KV calculator

[điền: bytes/token của ba config, công thức đã dùng, và so sánh với số llama-server báo ở cùng -c. Lệch bao nhiêu, vì sao.]

## 2 · Thứ tự prompt

[điền: TTFT trung vị của A, B (reuse 0), B (reuse 256) và cache_n. Trước khi đo bạn dự đoán gì? Kết quả có khác dự đoán không, vì sao?]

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

Có sử dụng Codex (OpenAI) hỗ trợ tìm hiểu yêu cầu, chuẩn bị môi trường và rà soát tài liệu. Kết quả chuẩn bị được kiểm tra bằng bộ test của lab và chạy thử model trên máy.
