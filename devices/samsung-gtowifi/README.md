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
- Trước khi nạp lk2nd: LineageOS 22.2 (bản gtowifi), root FolkPatch, LineageOS Recovery.
- Màn hình: `jd9367_wxga_video_txd`. Cảm ứng FocalTech (i2c ghi `ft3528`). Loa: 2 x aw87319.
- Công cụ: Termux trên máy; điện thoại thứ hai có Bugjaeger và Brokkr (OTG).

## MỐC ĐÃ ĐẠT: lk2nd chạy được (2026-12-22)
Màn hình lk2nd xác nhận:
- `lk2nd-msm8952`, `23.1-next-de1b35f4-20261218-dirty` (dirty là do có bản vá)
- Model: Samsung Galaxy Tab A 8.0 2019
- Panel: `qcom,mdss_dsi_jd9367_wxga_video_txd`
- Bootloader: `T295XXU4CVG3`, ARM64 available

Phân vùng boot của máy hiện chứa lk2nd (chưa có hệ điều hành đặt sau), trừ khi đã nạp lại `quay-lai.tar`.

## Đã làm
1. Sao lưu boot đang chạy (có root) thành `quay-lai.tar`, mã SHA khớp phân vùng.
2. Workflow `.github/workflows/build-lk2nd-gtowifi.yml`: lk2nd msm8952 + `lk/cheip-sd.patch`, đổi match-bootloader `T290*` thành `T29*`.
3. Nạp lk2nd chưa gói -> `SECURE CHECK FAIL: boot.img`. Nạp `quay-lai.tar` khôi phục được.
4. Thêm bước gói Samsung (SEANDROIDENFORCE, SignerVer02, AVBf, đủ 64 MiB), artifact `lk2nd-samsung`. Nạp `lk2nd.tar` bằng Brokkr (ô AP): **thành công**.

## Việc tiếp theo
1. Kernel mainline cho gto (tham khảo kernel T290), bắt đầu bằng khởi động tối thiểu từ microSD. Cần thẻ trống từ 8 GB (sẽ bị xóa).
2. Hệ thống Cheip OS theo `docs/PORTING.md`. Chưa kiểm chứng: cảm ứng, Wi-Fi, âm thanh, modem LTE.
3. Người dùng muốn (chưa làm): workflow tự kiểm tra SHA256 trước khi đóng artifact.

## Khôi phục
Download mode: trong menu lk2nd chọn `Bootloader`; hoặc tắt máy, giữ Tăng + Giảm âm lượng, cắm cáp, bấm Tăng. Brokkr: chọn `quay-lai.tar` ở ô AP. Không Factory reset, không đụng PIT/USERDATA. Không chọn `EDL` trong menu lk2nd.

## Tham khảo
- https://github.com/yarons/gtowifi_lineageos (kernel mainline T290, cách gói boot Samsung)
- https://github.com/Kerem4838/debian-on-gtowifi (Debian mainline, có panel JD9367)
- https://github.com/msm8916-mainline/lk2nd
