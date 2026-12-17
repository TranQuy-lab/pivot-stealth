# Báo cáo ngắn — Chạy ngầm server.py

**Mục tiêu:** server (`server.py`) chạy ngầm, khó bị thấy, trên Linux hoặc Windows. Agent không đổi (Python thuần).

---

## 1. Hiện trạng ban đầu

- `ps` thấy rõ `python3 server.py` và `python3 agent.py`.
- Cổng `8443` và `1080` hở, token cứng `LAPTOP-TOKEN-999`.
- File `*.pid`, `*.log` nằm cạnh mã; log tăng mỗi vòng vì `print()`.
- Chạy trong terminal → tắt terminal là chết.

## 2. Đã làm

| Thay đổi | Cách làm |
|---|---|
| Sống khi đóng terminal | `setsid` + chuyển `stdout/stderr/stdin` về `/dev/null` |
| Giả tên tiến trình | `prctl(PR_SET_NAME)` → `comm` = `kworker/0:1` (server), `ksoftirqd/0` (agent) |
| Giả `argv[0]` | `exec -a /usr/lib/systemd/systemd-resolved` |
| Tắt log stdout | biến môi trường `QUIET=1` → `print` thành no-op |
| Đổi cổng, bind loopback | `C2_PORT=18443`, `PROXY_PORT=18081`, `127.0.0.1` |
| Gọn file rác | pid ghi vào `/dev/shm`, không để `.log` cạnh mã |

Có sẵn `run.sh` cho Linux (start/stop/status) và `run-win.bat` cho Windows (dùng `pythonw.exe` để không mở cửa sổ console).

## 3. Kết quả test

```
pid 3289266  comm=kworker/0:1   args=/usr/lib/systemd/systemd-resolved ./server.py
pid 3289271  comm=ksoftirqd/0   args=/usr/lib/systemd/systemd-journald ./agent.py
ss: 127.0.0.1:18443, 127.0.0.1:18081  →  kworker/0:1
curl -x 127.0.0.1:18081 http://example.com/   → 200, 577 bytes
curl -x 127.0.0.1:18081 https://example.com/  → 200, 577 bytes
```

Chạy liên tục 45 phút sau khi đóng tiến trình cha, vẫn thông.

**Chưa test:** nhánh Windows (`run-win.bat`), máy hiện tại là Linux.

## 4. Giới hạn

- Cùng một tài khoản vẫn thấy được bằng `ps -u $USER -f`, `ss -ltnp`, `lsof -p` — giới hạn của kernel, không phải của script.
- Windows: không có `prctl`, tên trong Task Manager vẫn là `pythonw.exe`.
- Muốn ẩn thật khỏi cùng tài khoản phải viết module nhân (LKM) — ngoài phạm vi.

## 5. Kết luận

Đã đạt mức: người nhìn lướt không thấy, không chiếm console, sống khi đóng terminal. Người chủ động rà soát vẫn tìm ra được.
