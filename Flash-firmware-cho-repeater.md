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

## 3. Cấu hình Repeater
* Nhấn Configure via USB ở đây
<img height="512" alt="image" src="https://github.com/user-attachments/assets/db07bdcc-f319-4816-8a81-ba05d3d4e677" />

* Hoặc nhấn Repeater Setup trang https://flasher.meshcore.co.uk/
<img height="512" alt="image" src="https://github.com/user-attachments/assets/e98a8640-790b-4ec9-8950-2214021a3db6" />

* Nhấn Connect
<img height="512" alt="image" src="https://github.com/user-attachments/assets/be525959-2a15-4eb7-b44a-970e92d1945a" />

* Nhấn Connect. 
* Nếu nhấn vài lần báo lỗi thì nên F5 trang web và thử lại
<img height="512" alt="image" src="https://github.com/user-attachments/assets/bc3f3de6-2a68-42ba-ace2-6f75337a0ff3" />

* Hiện trang cấu hình repeater
<img height="512" alt="image" src="https://github.com/user-attachments/assets/0d40f6e6-6d11-45ba-9853-0a82431f982d" />

* Đặt tên repeater theo địa danh (ví dụ tên phường)
<img  height="512" alt="image" src="https://github.com/user-attachments/assets/2d904f2e-c57e-467f-b4ab-69f43271f346" />

* Nhấn hình lá cờ để chọn vị trí của repeater
<img height="512" alt="image" src="https://github.com/user-attachments/assets/359ce2b0-ba98-4ee6-b475-2fc8da01e52a" />

* Chọn và nhấn Set Location
<img height="512" alt="image" src="https://github.com/user-attachments/assets/87495806-ae46-4d04-b906-9b2214ee73f4" />

* Thiết lập Admin Password. Cái này rất quan trọng cho việc quản trị Repeater từ xa sau này.
<img height="512" alt="image" src="https://github.com/user-attachments/assets/496c1dd3-dca6-45bd-8831-d45463f494fc" />

* Thiết lập thông số Radio. Cái này rất quan trọng cho việc kết nối.
* Ở ô Preset, chọn Vietnam
* Nhấn Save Settings
<img height="512" alt="image" src="https://github.com/user-attachments/assets/f25b87d7-395a-4ad8-9890-f2b7d167fbcc" />

* Nhấn Reboot để thông số Radio có hiệu lực
<img height="512" alt="image" src="https://github.com/user-attachments/assets/76015717-fdcd-4ec1-8842-0b3eed4f6a45" />

* Connect lại vào repeater
<img height="512" alt="image" src="https://github.com/user-attachments/assets/bf2cbf1f-f823-4dd1-b5f7-1e1769f3df6d" />

* Nhấn Send Advert vài lần để node bên cạnh thêm repeater này vào danh sách contact
<img height="512" alt="image" src="https://github.com/user-attachments/assets/81706baa-5781-4c3a-9c51-afe72b29cc6e" />

* Vào app Meshcore, kết nối với 1 node gần repeater. 
* Trong Contacts, chọn repeater > Manage > Xem truy cập được repeater với admin password khi nãy không.

Done.



























