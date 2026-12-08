# Quy ước làm Lab 22

- Làm theo phạm vi được giao và yêu cầu trong README, RUBRIC, guide. Giữ cách
  làm đơn giản, tận dụng starter; không sửa đề gốc, test, dữ liệu hay số mẫu.
- Sinh viên: Nguyễn Đức Khương Lam, MSSV 2A202604020. Người dùng đã xác nhận
  coach cho phép hỗ trợ AI, kể cả triển khai và biên tập báo cáo.
- Dùng Python 3.12 trong `.venv`, quản lý bằng uv. Các phép đo dùng thư viện
  chuẩn; pytest chỉ phục vụ kiểm tra. llama.cpp b12977 bản Linux CUDA 12.8
  được cài riêng ở `~/.local/share/llama.cpp/b12977-cuda12.8/llama-b12977`.
  Xem `docs/SETUP.md` để kích hoạt môi trường.
- Ghi dự đoán prompt, ngưỡng gate và SLO trước phép đo tương ứng. Không sửa
  tay kết quả, log hoặc thời điểm để hợp thức hóa số đo. Không dùng số mẫu
  của GV làm số của máy này; giữ model và base logits ngoài Git.
  Dự đoán viết ngắn, đơn giản theo hiểu biết ban đầu; không thêm giải thích
  nếu đề không yêu cầu. Giữ nguyên ý đã ghi trước khi có kết quả.
- Report theo đúng sáu mục của Lab 22, tham khảo văn phong Day 19: tiếng Việt
  tự nhiên, trung lập, ngắn gọn. Nêu cách làm, kết quả chính và nhận xét;
  chỉ giữ số liệu, ID và thuật ngữ cần để trả lời đề. Đặt lệnh chạy và chi tiết
  tái lập trong tài liệu bằng chứng, dùng liên kết ngắn trong phần diễn giải.
  Không đưa ghi chú tiến độ, lịch sử tìm kiếm hay trao đổi vào tài liệu bài nộp.
  Khai báo AI đúng phạm vi hỗ trợ và cách kiểm chứng, vừa đủ.
- Trước khi xác nhận xong, đối chiếu từng yêu cầu với kết quả thực tế, kiểm
  số trong report và liên kết bằng chứng. `python -m pytest -q tests` kiểm
  helper; `python verify.py` kiểm bài nộp sau khi đủ bốn phần, không cho điểm.
- Giữ checkpoint và log thao tác riêng dưới `~/.local/share/codex-work/`.
  Commit/push từng CP sau khi rà soát. Khoảng thời gian mỗi CP khoảng 10–25
  phút tùy độ khó; CP dài dành nhiều thời gian hơn. Dùng thời gian thực,
  không chỉnh timestamp hay căn commit đúng sát mốc.
