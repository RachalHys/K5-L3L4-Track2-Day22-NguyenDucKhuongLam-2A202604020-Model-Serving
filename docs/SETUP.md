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

Lệnh KV ở bước chuẩn bị chỉ thử phần tính; phần đối chiếu với server thực hiện
ở phần 1.

## Base logits cho KLD

Base logits được tạo tại máy từ bản BF16, dùng văn bản của lab với context 512
và 8 chunk:

```bash
"$LLAMA_BIN_DIR/llama-perplexity" -m models/Qwen3-8B-BF16.gguf \
  -f data/logix/kld_text.txt -c 512 --chunks 8 \
  --kl-divergence-base models/Qwen3-8B-base.kld
```

File đối chứng đã sẵn sàng cho phần 3. Truyền file qua `--kld-base`, giữ cùng
context và số chunk.

Các phép đo chính chưa chạy. Ngưỡng gate, dự đoán prompt và SLO sẽ được ghi
trước phép đo tương ứng. Chỉ chạy `python verify.py` để tổng kiểm bài nộp
sau khi đã có kết quả của cả bốn phần.

Model, base logits, môi trường Python và log server được giữ ở máy,
không đưa vào Git.
