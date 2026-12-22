# Port Cheip OS sang Samsung Galaxy Tab A 8.0 2019 (SM-T295) - ghi chú bàn giao

Cập nhật: 2026-12-22. Agent mới: đọc file này, `docs/PORTING.md`, `docs/PORT-WITH-CLAUDE.md`, `docs/OTA.md`.

## Người dùng và quy tắc
- Chưa từng viết mã. Trả lời bằng tiếng Việt, từng bước, nói rõ bấm/gõ gì.
- GitHub: được đọc; tạo, sửa, xóa phải hỏi trước.
- Hỏi trước mọi lệnh ghi vào máy (flash, dd, ghi bộ nhớ).
- Mỗi lần khởi động lại chỉ đổi một thứ.
- Không đưa file vendor, bản dump, số sê-ri vào git.
- Build bằng GitHub Actions trong fork này.

## Máy
- SM-T295 (LTE, gto), Snapdragon 429, RAM 2 GB, bootloader T295XXU4CVG3, đã mở khóa.
- LineageOS 22.2 (bản gtowifi), root FolkPatch, LineageOS Recovery.
- Màn hình: `jd9367_wxga_video_txd`. Cảm ứng FocalTech (i2c ghi `ft3528`). Loa: 2 x aw87319.
- Công cụ: Termux trên máy; điện thoại thứ hai có Bugjaeger và Brokkr (OTG).

## Đã làm
1. Sao lưu: boot đang chạy (có root) đóng thành `quay-lai.tar`, mã SHA khớp phân vùng.
2. Workflow `.github/workflows/build-lk2nd-gtowifi.yml`: lk2nd msm8952 + `lk/cheip-sd.patch`, đổi match-bootloader `T290*` thành `T29*`.
3. Nạp lk2nd chưa gói -> `SECURE CHECK FAIL: boot.img`. Đã nạp `quay-lai.tar`, khôi phục được.
4. Thêm bước gói Samsung (SEANDROIDENFORCE, SignerVer02, AVBf, đủ 64 MiB). **Chưa build/nạp thử.**

## Việc tiếp theo
1. Actions -> Run workflow -> tải `lk2nd-samsung`, kiểm tra SHA256 của `lk2nd.tar`.
2. Hỏi người dùng rồi mới nạp `lk2nd.tar` vào ô AP của Brokkr.
3. Kiểm tra: menu lk2nd, `fastboot getvar all` (model, compatible `samsung,gtowifi`). Không flash/erase.
4. Kernel mainline, Cheip OS trên microSD. Chưa có thư mục port cho máy này; modem LTE chưa được kiểm chứng.

## Khôi phục
Download mode: tắt máy, giữ Tăng + Giảm âm lượng, cắm cáp, bấm Tăng. Brokkr: chọn `quay-lai.tar` ở ô AP. Không Factory reset, không đụng PIT/USERDATA.

## Tham khảo
- https://github.com/yarons/gtowifi_lineageos (kernel mainline T290, cách gói boot Samsung)
- https://github.com/Kerem4838/debian-on-gtowifi (Debian mainline, có panel JD9367)
- https://github.com/msm8916-mainline/lk2nd
