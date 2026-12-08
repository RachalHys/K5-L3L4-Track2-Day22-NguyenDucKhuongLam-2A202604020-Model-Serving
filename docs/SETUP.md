# Chuẩn bị Lab 22

Bài dùng Qwen3-8B với hai bản Q4_K_M và Q8_0, chạy bằng llama.cpp b12977
trên Linux WSL2. Thông tin máy và kết quả kiểm tra được lưu trong
[bằng chứng chuẩn bị](../results/setup.json), [log test](../results/setup-tests.txt).
Đã chạy đạt 41 test và thử thành công cả hai bản quant trên GPU.

| Thành phần | Nguồn tải |
|---|---|
| llama.cpp b12977, CUDA 12.8 | [GitHub](https://github.com/ggml-org/llama.cpp/releases/tag/b12977) |
| Qwen3-8B Q4_K_M và Q8_0 | [Qwen · Hugging Face](https://huggingface.co/Qwen/Qwen3-8B-GGUF) |
| Qwen3-8B BF16, dùng tạo base logits | [Unsloth · Hugging Face](https://huggingface.co/unsloth/Qwen3-8B-GGUF/blob/a6adef130ffb23ddaf1a62fec9dced968c9bc482/Qwen3-8B-BF16.gguf) |

## Môi trường

Python 3.12.3, quản lý bằng uv. Các script của lab chỉ dùng thư viện chuẩn;
pytest là gói bổ sung để chạy bộ test được cấp.

```bash
uv venv --python /usr/bin/python3 .venv
uv pip install --python .venv/bin/python -r requirements.txt
source .venv/bin/activate
export LLAMA_BIN_DIR="$HOME/.local/share/llama.cpp/b12977-cuda12.8/llama-b12977"
```

llama.cpp dùng bản Ubuntu x64 CUDA 12.8 và bộ thư viện đi kèm. Giải nén dưới
`~/.local/share/llama.cpp/b12977-cuda12.8/`, rồi liên kết ba thư viện CUDA
vào thư mục `llama-b12977`.

## Model và kiểm tra

```bash
python tools/get_models.py --tier 16gb
python -m pytest -q tests
python steps/1_kv.py
"$LLAMA_BIN_DIR/llama-server" --list-devices
```

Lệnh KV trên kiểm tra phần tính từ config.

## Base logits cho KLD

Base logits được tự tính bằng `llama-perplexity`, theo cách có sẵn trong starter
phần 3. Dùng Qwen3-8B BF16 từ nguồn ở bảng trên, văn bản của lab, context 512
và 8 chunk:

```bash
"$LLAMA_BIN_DIR/llama-perplexity" -m models/Qwen3-8B-BF16.gguf \
  -f data/logix/kld_text.txt -c 512 --chunks 8 \
  --kl-divergence-base models/Qwen3-8B-base.kld
```

Khi đo KLD, truyền file qua `--kld-base`, dùng cùng context và số chunk.

## Các phép đo

Chạy các starter theo [README](../README.md), với tham số dùng trong bài:

| Phần | Tham số |
|---|---|
| KV | Context 4.096; KV f16 và q8_0 |
| Prompt | 20 lượt mỗi biến thể; 1 slot; sinh 8 token |
| Quant | pp512 và tg128, lặp 5 lần; KLD 8 × 512; 30 câu tiếng Việt so với Q8_0 |
| Tải | Q4_K_M; 1, 2, 4 slot và thử thêm 8 slot; 20 request mỗi mức; sinh 32 token; prefix chung; seed 22 |

Phần quant dùng `--reference Qwen3-8B-Q8_0.gguf`. Phần tải chọn rate tự động,
SLO TTFT p95 ≤ 2 s và ITL ≤ 100 ms. Các tham số, số đo và biểu đồ nằm trong
`results/`; kết quả tổng kiểm ở [log kiểm tra bài nộp](../results/checks/verify.txt)
và [log test](../results/checks/tests.txt).

Phần mở rộng dùng hàm `trim_demo` của starter phần 2 để thử cắt đoạn đầu prompt;
[kết quả cắt prompt](../results/extensions/trim_demo.json). Thử riêng 8 slot
với cùng dãy rate của lượt cơ bản; [số đo](../results/extensions/sweep_8slots.json)
và [biểu đồ 8 slot](../results/extensions/sweep_8slots.svg).
