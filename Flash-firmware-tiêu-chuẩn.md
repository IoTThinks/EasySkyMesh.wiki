Hướng dẫn này giúp flash firmware cho companion và repeater
* Hướng dẫn dùng bo Heltec v3. Các bo khác sẽ tương tự.
* Companion radio bluetooth là thiết bị sử dụng kèm với MeshCore App trên điện thoại thông minh.
* Repeater là thiết bị mesh và repeat sóng để tăng vùng phủ sóng.

## 1. Chuẩn bị
* Nối dây usb-C từ bo vào laptop
* Device Manager của laptop sẽ hiện driver CP210x. 
* Nếu không hiện CP210x, thì cài driver [CP210x Universal Windows Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
<img height="512" alt="image" src="https://github.com/user-attachments/assets/25e7a8f1-920d-41e3-bef6-4638c499b129" />

## 2. Flash firmware
* Vào trang https://flasher.meshcore.co.uk/ > Chọn đúng bo của bạn cần flash.
<img height="512" alt="image" src="https://github.com/user-attachments/assets/2151b5b0-a164-4e5d-80fa-95537bd26b77" />

* Nhấn vào tên bo, chọn "Companion Radio bluetooth" hoặc "Repeater"
<img height="512" alt="image" src="https://github.com/user-attachments/assets/2014af8c-60c0-42c0-bf3a-6b36fb22212b" />

* Chọn Erase Device > Nhấn Flash
* Không chọn Erase Device nếu bạn đang nâng cấp phiên bản và muốn giữ lại cấu hình.
* Chọn Erase Device nếu bạn muốn xóa sạch cấu hình cũ hoặc chuyển đổi vai trò companion và repeater.
* Nếu bị báo lỗi không vào Boot mode được, thì nhấn đè nút Boot và nhấn nút Reset rồi thả nút Reset. Và thử lại.
<img height="512" alt="image" src="https://github.com/user-attachments/assets/a937a965-4420-4a17-a4c2-025f52182b2b" />

* Chọn CP210x và nhấn Flash
<img height="512" alt="image" src="https://github.com/user-attachments/assets/6bedecaf-d624-4610-a910-74e76673a503" />

* Nếu flash thành công sẽ hiện như sau
<img height="512" alt="image" src="https://github.com/user-attachments/assets/0c5844be-e005-4d91-a59c-1b2b82d1730e" />

Enjoy.






















