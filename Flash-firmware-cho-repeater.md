Hướng dẫn này giúp flash firmware cho repeater
* Hướng dẫn dùng bo Heltec v3. Các bo dựa trên ESP-S3 sẽ tương tự.

## 1. Chuẩn bị
* Nối dây usb-C từ bo vào laptop
* Device Manager của laptop sẽ hiện driver CP210x. 
* Nếu không hiện CP210x, thì cài driver [CP210x Universal Windows Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
<img height="512" alt="image" src="https://github.com/user-attachments/assets/25e7a8f1-920d-41e3-bef6-4638c499b129" />

## 2. Flash firmware
* Vào trang https://flasher.meshcore.co.uk/ > Chọn đúng bo cần flash. Ở đây là Heltec v3
<img height="512" alt="image" src="https://github.com/user-attachments/assets/2151b5b0-a164-4e5d-80fa-95537bd26b77" />

* Nhấn vào tên bo, chọn Repeater
<img height="512" alt="image" src="https://github.com/user-attachments/assets/2014af8c-60c0-42c0-bf3a-6b36fb22212b" />

* Chọn Erase Device > Nhấn Flash
* Không chọn Erase Device nếu bạn đang nâng cấp phiên bản cho repeater
* Nếu bị báo lỗi không vào Boot mode được, thì nhấn đè nút Boot và nhấn nút Reset rồi thả nút Reset. Và thử lại.
<img height="512" alt="image" src="https://github.com/user-attachments/assets/a937a965-4420-4a17-a4c2-025f52182b2b" />

* Chọn CP210x và nhấn Flash
<img height="512" alt="image" src="https://github.com/user-attachments/assets/6bedecaf-d624-4610-a910-74e76673a503" />

* Nếu flash thành công sẽ hiện như sau
<img height="512" alt="image" src="https://github.com/user-attachments/assets/0c5844be-e005-4d91-a59c-1b2b82d1730e" />






















