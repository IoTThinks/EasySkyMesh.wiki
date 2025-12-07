Repeater là thiết bị dùng để kết nối peer-to-peer với nhau tạo thành 1 mạng LoRa Mesh rộng lớn:
- Thường được đặt cao và thông thoáng để có tầm phủ sóng lên đến 5-10km không vật cản.
- Các companion sẽ gửi tin trực tiếp qua các companion khác nếu ở gần.
- Các companion sẽ gửi tin qua mạng lưới repeater để để đến các companion ở xa.
- Các cảm biến cũng sẽ gửi tin qua mạng lưới repeater

<img height="384" alt="image" src="https://github.com/user-attachments/assets/963c6b98-8405-4c48-8148-9fb44b430cef" />

## Vị trí đặt repeater
* Đặt nằm ngang hoặc treo đứng. Anten hướng lên trên. Mặt panel năng lượng mặt trời hướng lên đỉnh hoặc hướng nắng.
* Đặt ở vị trí cao nhất có thể. Vị trí thông thoáng. Thông thoáng 360 độ là tốt nhất. 
* Cách mái tôn kim loại 1 mét.

## Cổng giao tiếp
Repeater sẽ có các cổng giao tiếp như sau:
* Nút Boot: Khi nạp code thì thường KHÔNG cần dùng. Đôi khi cần thì nhấn đè BOOT và nhấn nhả RESET để vào chế độ nạp code.
* Lỗ USB-C: Cấp nguồn, sạc pin hay nạp firmware
* Nút Reset: Để reset repeater

<img height="384" alt="image" src="https://github.com/user-attachments/assets/f0e912c8-a4da-442c-b3fd-452de0c5c337" /> 
<img height="384" alt="image" src="https://github.com/user-attachments/assets/b3131e0a-5154-4392-929d-89a60e1ab7a4" />

## Remote Management
Repeater được quản lý qua sóng LoRa tầm xa từ 1 companion
* Dùng điện thoại bật MeshCore app và vào companion
* Trong Contacts, chọn repeater.
* Nếu không thấy repeater thì bạn nhấn nút RESET của repeater và đợi 18 giây để repeater gửi Advert cho companion của bạn.
* Mặc định là Reset Path để Log In - Flood, hoặc bạn Reset Path để Log In - Flood
* Nếu repeater ở gần thì sau lần Flood đầu nó sẽ thành Login - Direct
* Nếu repeater ở xa thì sau lần Flood đầu nó sẽ thành Login - X Hops, hoặc bạn có thể Set Path để chỉ định các hop tới repeater của bạn.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/44894412-2fc8-4b44-9478-f0c29a58b1c7" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/be2ad0a3-7dda-4521-8d4c-b4eb5616b95b" />

* Login vào trang Remote Management. Có thể phải đợi 10 giây nếu dùng app miễn phí.
* Các thông tin trong repeater phải nhấn  &orarr; để hiển thị chứ không hiện thị tự động.
* Thông tin Cấu hình ở trang Settings
* **QUAN TRỌNG**: Nhấn nút &orarr; để hiện thông tin
* **QUAN TRỌNG**: Nhấn nút &check; để lưu.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/dc195f4b-f265-4e4c-84ef-b6d42e8a2200" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/528cf2ce-b893-4aae-ae25-bf8cd53fb68b" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/a7f73ce2-8640-44cc-882d-9490453b9217" />

* Các lệnh cao cấp hơn sẽ nằm ở CLI
* Chọn Command Help để xem danh sách các lệnh hỗ trợ. Nhấn vào lệnh muốn thực thi.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/051920e6-ede2-48a6-ab0a-4a4ed3eb4b8e" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/30365943-34aa-43d1-97b9-a92e1032554d" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/35823298-e72b-4ef7-9794-e0beb571f69f" />

Enjoy.









