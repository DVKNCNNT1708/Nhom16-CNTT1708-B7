# Minh chứng Buổi 1

Thư mục này dùng để nộp minh chứng thiết lập môi trường lab.

## Sinh viên điền thông tin

- Họ tên sinh viên 1: Trần Anh Tú
- Mã sinh viên: 1771020706
- Nhóm: Nhóm 16
- Vai trò dự kiến trong nhóm: Backend Developer & System Architect (Thiết kế kiến trúc hệ thống, xây dựng Notification Engine, cấu hình RabbitMQ & Docker).

- Họ tên sinh viên 2: Lê Hồng Phi 
- Mã sinh viên: 1771020530
- Nhóm: Nhóm 16
- Vai trò dự kiến trong nhóm: Frontend Developer & Integration Specialist (Phát triển ứng dụng Mobile bằng Flutter, tích hợp Firebase Push & SignalR Client).

- Hệ điều hành: Windows 10 (Sử dụng Docker Desktop & WSL 2)
- Ghi chú: Hệ thống đã được kiểm tra và vận hành ổn định trên môi trường Windows 10. Nhóm đã hoàn thành thiết lập lab và sẵn sàng cho các giai đoạn phát triển tiếp theo.

## Các file minh chứng nên có

- `tool-versions.txt`
- `docker-version.txt`
- `compose-version.txt`
- `hello-world.txt`
- `smoke-test-result.txt`
- `image-list.txt`
- `git-log.txt`
- `checklist.md`
- `known-issues.md`
- `service-boundary.md`

## Cách sinh file tự động

macOS/Linux:

```bash
./scripts/collect_session01_evidence.sh
```

Windows:

```powershell
.\scripts\collect_session01_evidence.ps1
```
