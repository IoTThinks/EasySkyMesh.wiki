Companion là thiết bị kết nối với MeshCore app trên điện thoại di động. Companion được dùng trong các trường hợp sau:
- Nhắn tin từ điện thoại di động có Companion qua các điện thoại di động có companion khác trong mạng lưới LoRa Mesh
- Quản lý các repeater và room server từ xa qua LoRa Mesh.
- Bo có thể được flash sử dụng chế độ Companion hoặc repeater hoặc room server.

<img height="384" alt="image" src="https://github.com/user-attachments/assets/991672b8-c965-4572-a299-1f2ed0686ea5" />

## Kết nối Bluetooth lần đầu
* Bật nguồn của companion hoặc cắm nguồn vào lỗ USB-C, nhớ số PIN trên màn hình Companion
<img height="384" alt="image" src="https://github.com/user-attachments/assets/4beafc41-14dd-4a96-b067-3b52194cc514" />

* Bật ứng dụng Mesh Core trên điện thoại, nhấn Connect
* Nhấn vào thiết bị mới tạo
* Điền mã PIN vào, nếu quên thì nhấn nút RESET (nút ở dưới) để hiện lại PIN

<img height="384" alt="image" src="https://github.com/user-attachments/assets/ef5617bb-86ed-4080-8de7-b41ca6d85dd1" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/c169c98c-c848-4e5f-b119-14aa86070a2c" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/8f4ec636-d302-4e53-9a94-92b9440bba48" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/316f0e83-fb73-4596-b163-a1ba285788dc" />

* Đổi tên mong muốn ở ô Name
* **QUAN TRỌNG**: Nhấn Choose Preset để chọn tần số. Nhấn nút &check; ở góc trên phải để lưu.
* **QUAN TRỌNG**: Kéo xuống dưới và chọn Vietnam. Nhấn nút &check; ở góc trên phải để lưu.
* **QUAN TRỌNG**: Nhấn Reboot để cấu hình tần số có hiệu lực
<img height="384" alt="image" src="https://github.com/user-attachments/assets/e0d545d0-6c9d-4ce9-a280-653dedef307f" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/cc99ec70-d14c-40ac-a6b9-cd6b78f4ea69" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/007883f3-bbef-49c3-9568-af5b2437efcc" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/b2f7bff3-d37e-4fcb-8571-71aa07bc3020" />

## Giới thiệu nhanh
* Sau khi login, ban đầu danh sách Contacts chứa các Companion, Repeater và Room Server còn trống. Việc này là bình thường.
* Nhấn nút Advert, chọn Advert > Flooded Routed, nhấn vài lần để phát tin cho các thiết bị mesh khác xung quanh biết.
* Một lát sau, các thiết bị khác sẽ gửi Advert và companion của bạn sẽ tự thêm vào Contact.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/d2dbd8a7-a653-499e-a134-b8e01096570c" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/a03711a3-b475-41db-b783-e2b3deaca36b" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/7928d3e0-aa66-4a0a-acb5-6a7ae8e722f4" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/f6fbad3b-7104-4f79-921c-fd699b86f91b" />

* Nhấn nút &vellip; để xem thêm các tính năng khác
* Nhấn My Contact Code để gửi QR Code cho các bạn khác ở xa
<img height="384" alt="image" src="https://github.com/user-attachments/assets/8021fef3-3cb9-4f72-97e1-c3f6d2a5782d" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/5dafd9db-e778-43d5-8e85-73d05f906b02" />

## Nhắn tin trực tiếp tới 1 companion khác
* Companion của mình phải nhận được advert của conpanion đến. Hoặc mình phải thêm Contact bằng cách thêm QR code của bạn đến.
* Trong Contacts, tìm companion mong muốn. 
* Nếu hiện "Delivered" là đã gửi / nhận thành công.
* Path: Direct (Trực tiếp) hoặc Flood (Gửi mass) hoặc x hops (qua bao nhiêu repeater).
<img height="384" alt="image" src="https://github.com/user-attachments/assets/5909c275-f3d8-43f9-8870-046df2968c6b" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/a08140c5-0172-4471-bc31-cd83dd9fece0" />

## Nhắn tin cho group
* Trong Channels, Nhắn tin vào channel Public, mọi companion nếu trong tầm phủ sóng của hệ LoRa Mesh sẽ nhận được. Nên sử dụng chức năng này khi test.
* Nhấn đè vào tin nhắn > Heard Repeats để xem đường truyền có bao nhiêu hops và qua repeater nào
* <Unknown Repeater> là từ Room Server
<img height="384" alt="image" src="https://github.com/user-attachments/assets/473863fd-ec53-435c-ada3-c68e4e74c73b" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/9b5127bf-1c0b-484d-8bbd-718b833dffb5" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/df328d46-879f-4598-92ea-d68658ae878d" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/03fd406c-cb7a-4e74-952a-602fb210d9a3" />

* Bạn có thể nhấn nút &vellip; > Add Channel để thêm channel riêng và riêng tư
* Bạn có thể chia sẻ QR code để bạn khác vào channel
* Dữ liệu chat trong channel riêng thì các bạn khác sẽ không vào và xem nội dung được.
<img height="384" alt="image" src="https://github.com/user-attachments/assets/f9ec736d-b67a-42a3-b224-82ec2fd90772" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/b81b08ae-9d71-4926-9549-abab0d2e10e2" />
<img height="384" alt="image" src="https://github.com/user-attachments/assets/4297105f-0981-48ec-9ae6-ca8d42d18fb3" />














