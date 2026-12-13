## hackvohantienBIDV
**Đề bài:**

<img width="1090" height="276" alt="image" src="https://github.com/user-attachments/assets/05273138-a348-4db8-84f4-e03ebb2c950d" />

Tải đề ở đây: [hackvohantienbidv.tar](./hackvohantienbidv.tar)\
<br>


- Sau khi tải bài về và giải nén ta có được thư mục `hackvohantienbidv` chứa file `hackvohantienbidv.apk`
  
- Chạy lệnh file để kiểm tra biết được đây là file Android package (APK)

- Vì file APK là 1 file nén nhiều file zip chứa nhiều file bên trong nên phải giải nén để kiểm tra strings

<img width="915" height="156" alt="image" src="https://github.com/user-attachments/assets/417b15a8-77a9-4469-b9b2-abb9b161c068" />

- Sau khi giải nén có được thư mục `extracted`, `cd extracted` tìm được file `classes.dex` là file chứa code
  
<img width="1016" height="89" alt="image" src="https://github.com/user-attachments/assets/6d798fba-9ad1-4db8-b75a-35e53a39aeac" />

<img width="915" height="184" alt="image" src="https://github.com/user-attachments/assets/04bd4bc0-8f04-44ec-9603-01e9afe1db24" />


- `strings classes.dex` ta có được các string
 <img width="735" height="1309" alt="image" src="https://github.com/user-attachments/assets/77d24ae4-9c02-43e4-a741-0cee63325cf1" />

- Qua đó ta suy đoán được format của flag là `W1{...}`, có thể là flag chia ra làm 2 phần và phải chạy qua 2 hàm check mới tìm được flag `checkPart1`, `checkPart2`.


- Để kiểm chứng suy đoán và tìm thêm thông tin sử dụng công cụ JADX để decompile file APK thành Java cho dễ đọc

- Kiểm tra thêm strings trong `resources` ta thấy có flag `W1{th1s_1s_n0t_th3_fl4g_l0l}`, dùng flag này nộp bài nhưng không phải là flag đúng

<img width="909" height="372" alt="image" src="https://github.com/user-attachments/assets/2ea9e056-1a5e-4811-a43d-911142a4fac1" />
<img width="984" height="1280" alt="image" src="https://github.com/user-attachments/assets/d54ff920-c93d-432a-8d50-9bedbb63286d" />
<img width="1210" height="710" alt="image" src="https://github.com/user-attachments/assets/1c11a37c-a7f0-463a-9453-79e3b571646d" />

- Theo code, thấy được sau khi nhập input chương trình sẽ chạy hàm `Checker` để kiểm tra
- Vào hàm `Checker` xem thì thấy hàm chia ra thành 2 hàm nhỏ nữa là `checkPart1` và `checkPart2`, và kiểm chứng được flag có format là `W1{...}` và có độ dài là `21`
- Ngoài ra, code đã tạo 1 string khác loại bỏ phần `W1{}` chỉ lưu phần ở giữa, chia phần nội dung ở giữa `{}` làm 2 phần và truyền vào 2 hàm check nên ta chỉ cần tìm được input của 2 hàm check ghép lại là sẽ thành công tìm được flag của bài này.\
<br>
  
**Phân tích hàm `checkPart1`**

- Hàm này thực hiện phép xor từng chữ cái trong input với `KEY[vị trí % len(KEY)]` và kiểm tra xem có bằng giá trị tại vị trí tương ứng của ENC hay không
  
**=> Để tìm ra flag ta chỉ cần lấy từng giá trị của ENC xor lại với `KEY[vị trí % len(KEY)]` là sẽ có được phần đầu của flag.**

- Code python để tìm phần đầu của flag:
 ``` Python
ENC = [87, 8, 48, 88, 10, 2, 67, 1]
KEY = "droid"

for i in range(len(ENC)):
    a = ENC[i] ^ ord(KEY[i % len(KEY)])
    print(chr(a), end="")
```
***=> Tìm được phần đầu là `3z_1nf1n`***\
<br>

**Phân tích hàm `checkPart2`**

- Ý nghĩa code trong hàm `checkPart2` là đảo ngược input -> chuyển input sang string -> chuyển input thành mảng byte -> mã hóa mảng thành Base64 -> so sánh với `secret` 

- Lấy giá trị `secret` đã tìm được trong `resources` -> dịch từ Base64 sang string -> đảo ngược string -> Có được phần còn lai của flag

- Code python để tìm phần còn lại của flag:

``` Python
import base64

secret = "eTNuMG1fM3Qx"
p2 = base64.b64decode(secret).decode()
p2 = p2[::-1]
print(p2)
```
***=> Tìm được phần còn lai là `1t3_m0n3y`***\
<br>

**=> Flag: `W1{3z_1nf1n1t3_m0n3y}`**
