## hackvohantienBIDV
**Đề bài:**

<img width="1090" height="276" alt="image" src="https://github.com/user-attachments/assets/05273138-a348-4db8-84f4-e03ebb2c950d" />

Tải đề ở đây: [hackvohantienbidv.tar](./hackvohantienbidv.tar)\
<br>


- Sau khi tải bài về và giải nén ta có được thư mục `hackvohantienbidv` chứa file `hackvohantienbidv.apk`
-Chạy lệnh file để kiểm tra biết được đây là file Android package (APK)
-Vì file APK là 1 file nén nhiều file zip chứa nhiều file bên trong nên phải giải nén để kiểm tra strings
<img width="915" height="156" alt="image" src="https://github.com/user-attachments/assets/417b15a8-77a9-4469-b9b2-abb9b161c068" />

- Sau khi giải nén có được thư mục `extracted`, `cd extracted` tìm được file `classes.dex` là file chứa code
  
<img width="915" height="184" alt="image" src="https://github.com/user-attachments/assets/04bd4bc0-8f04-44ec-9603-01e9afe1db24" />

<img width="1016" height="89" alt="image" src="https://github.com/user-attachments/assets/6d798fba-9ad1-4db8-b75a-35e53a39aeac" />

- `strings classes.dex` ta có được các string
 <img width="735" height="1309" alt="image" src="https://github.com/user-attachments/assets/77d24ae4-9c02-43e4-a741-0cee63325cf1" />

- Qua đó ta suy đoán được format của flag là `W1{...}`, có thể là flag chia ra làm 2 phần và phải chạy qua 2 hàm check mới tìm được flag `checkPart1`, `checkPart2`.


- Để kiểm chứng suy đoán và tìm thêm thông tin sử dụng công cụ JADX để decompile file APK thành Java cho dễ đọc
<img width="984" height="1280" alt="image" src="https://github.com/user-attachments/assets/d54ff920-c93d-432a-8d50-9bedbb63286d" />
<img width="1210" height="710" alt="image" src="https://github.com/user-attachments/assets/1c11a37c-a7f0-463a-9453-79e3b571646d" />

- Theo code, thấy được sau khi nhập input chương trình sẽ chạy hàm `Checker` để kiểm tra
- Vào hàm `Checker` xem thì thấy hàm chia ra thành 2 hàm nhỏ nữa là `checkPart1` và `checkPart2`, và kiểm chứng được flag có format là `W1{...}` và có độ dài là `21`
  
**Phân tích hàm `checkPart1`**
 
- Flag: `W1{hangzhou_qiangshang_lake}`
