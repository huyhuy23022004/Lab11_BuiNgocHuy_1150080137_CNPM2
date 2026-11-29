# KẾ HOẠCH LÀM BÁO CÁO MIKEY BUS

## 1. Chốt phạm vi

- Giữ **1 Use Case tổng quát + 7 Use Case phân rã**.
- Bỏ **ACT-09** và **Sequence tác vụ nền**.
- Mục tiêu báo cáo: **120–135 trang**.
- Ảnh thực tế: **8–10 ảnh**, chụp sau khi làm xong giao diện.
- Deploy: cập nhật trạng thái sau khi triển khai thực tế.

## 2. Danh mục biểu đồ chốt

| STT | Mã | File | Trạng thái |
|---:|---|---|---|
| 1 | UC-TQ | `uc-tq.md` | Xong |
| 2 | UC-01 | `uc1.md` | Xong |
| 3 | UC-02 | `uc2.md` | Chưa làm |
| 4 | UC-03 | `uc3.md` | Chưa làm |
| 5 | UC-04 | `uc4.md` | Chưa làm |
| 6 | UC-05 | `uc5.md` | Chưa làm |
| 7 | UC-06 | `uc6.md` | Chưa làm |
| 8 | UC-07 | `uc7.md` | Chưa làm |
| 9 | ACT-01 | `act1.md` | Chưa làm |
| 10 | ACT-02 | `act2.md` | Chưa làm |
| 11 | ACT-03 | `act3.md` | Chưa làm |
| 12 | ACT-04 | `act4.md` | Chưa làm |
| 13 | ACT-05 | `act5.md` | Chưa làm |
| 14 | ACT-06 | `act6.md` | Chưa làm |
| 15 | SEQ-01 | `seq1.md` | Chưa làm |
| 16 | SEQ-02 | `seq2.md` | Chưa làm |
| 17 | SEQ-03 | `seq3.md` | Chưa làm |
| 18 | SEQ-04 | `seq4.md` | Chưa làm |
| 19 | SEQ-05 | `seq5.md` | Chưa làm |
| 20 | SEQ-06 | `seq6.md` | Chưa làm |
| 21 | ST-01 | `st1.md` | Chưa làm |
| 22 | ST-02 | `st2.md` | Chưa làm |
| 23 | ST-03 | `st3.md` | Chưa làm |
| 24 | ST-04 | `st4.md` | Chưa làm |
| 25 | CL-01 | `cl1.md` | Chưa làm |
| 26 | CL-02 | `cl2.md` | Chưa làm |
| 27 | ERD-01 | `erd.md` | Chưa làm |
| 28 | ARCH-01 | `arch.md` | Chưa làm |
| 29 | DEP-01 | `dep.md` | Chưa làm |

## 3. Nội dung 7 Use Case

| Mã | Tên | Gộp từ UC cũ |
|---|---|---|
| UC-01 | Xác thực, tài khoản, phiên, OTP, hồ sơ | UC-01 → UC-05 |
| UC-02 | Tìm chuyến, báo giá, giữ ghế | UC-06 → UC-07 |
| UC-03 | Đặt vé, thanh toán VNPAY/tiền mặt | UC-08 → UC-10 |
| UC-04 | Hủy vé, hoàn tiền | UC-11 |
| UC-05 | Vé điện tử, QR, soát vé | UC-12 → UC-13 |
| UC-06 | Loại xe, đội xe, tuyến, chuyến | UC-15 → UC-17 |
| UC-07 | Chi nhánh, tài khoản, ca–lương, báo cáo | UC-14, UC-18, UC-19 |

## 4. Nội dung 6 Activity

| Mã | Tên |
|---|---|
| ACT-01 | Tìm chuyến, giữ ghế, đặt vé |
| ACT-02 | Thanh toán VNPAY |
| ACT-03 | Bán vé quầy và xác nhận tiền mặt |
| ACT-04 | Hủy vé và hoàn tiền |
| ACT-05 | Phát hành và soát QR |
| ACT-06 | Tạo, điều phối và hủy chuyến |

## 5. Nội dung 6 Sequence

| Mã | Tên |
|---|---|
| SEQ-01 | Đăng nhập và refresh token |
| SEQ-02 | Giữ ghế, đặt vé và idempotency |
| SEQ-03 | Thanh toán VNPAY Return/IPN |
| SEQ-04 | Hủy vé và hoàn tiền |
| SEQ-05 | Soát QR và check-in |
| SEQ-06 | Tạo chuyến và kiểm tra trùng lịch |

## 6. Nội dung 4 State

| Mã | Tên |
|---|---|
| ST-01 | Vòng đời đơn đặt vé |
| ST-02 | Vòng đời chi tiết vé |
| ST-03 | Vòng đời chuyến xe |
| ST-04 | Vòng đời thanh toán |

## 7. Việc cần sửa trong báo cáo

- [ ] Chương 1: sửa mục lục, đánh số `1.1.1` / `1.1`.
- [ ] Chương 2: cập nhật mục lục; giữ 2.1–2.8; thay 19 UC bằng 7 UC.
- [ ] 2.2.4: xoá 19 bảng UCS cũ, viết 7 bảng UCS mới.
- [ ] 2.3: cập nhật còn 6 Activity, 6 Sequence, 4 State.
- [ ] 3.1.1: sửa theo trạng thái triển khai thực tế.
- [ ] 3.1.2: bỏ bảng thừa Telehealth; cập nhật test frontend 25 file / 70 test.
- [ ] 3.2.1: viết lại đúng tìm chuyến, giữ ghế, đặt vé; thay ảnh.
- [ ] 3.2.2: thay bằng VNPAY, hủy vé, hoàn tiền.
- [ ] 3.2.3: thay bằng phát hành và soát QR.
- [ ] 3.2.4: thay bằng điều hành chuyến, ca–lương, quản trị.
- [ ] 3.3: bỏ Telehealth/WebRTC/SePay/TURN/Playwright; dùng test thật.
- [ ] Kết luận, hướng phát triển, tài liệu tham khảo: viết lại theo Mikey Bus.
- [ ] Mục lục, số hình, số bảng: cập nhật cuối cùng.

## 8. Ảnh cần chụp

- [ ] Landing Page Web
- [ ] Tìm chuyến Mobile
- [ ] Chọn ghế Mobile
- [ ] Phòng vé Web
- [ ] Đơn vé/hoàn tiền Web
- [ ] Thanh toán VNPAY
- [ ] Vé QR Mobile
- [ ] Quét QR tài xế
- [ ] Dashboard Web
- [ ] Ca làm/Bảng lương Web

## 9. Thứ tự thực hiện

1. Tạo đủ 29 file XML.
2. Sửa mục lục và 3.2.
3. Sửa 3.3, kết luận, tài liệu tham khảo.
4. Chèn ảnh thật.
5. Kiểm tra số trang, số hình, số bảng.
6. Cập nhật deploy sau khi triển khai.
