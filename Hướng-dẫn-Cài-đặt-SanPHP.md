**Hướng dẫn cài đặt mongodb để chạy trang fun.local **
Ngày cài đặt : 23/7/2013
## **Chuẩnbị:**
### 1. 1.	Download mongodb đúng với phiên bản hệ điều hành 64bit, 32bit 
Hiện tại đang dùng bản monggodb 2.4.5 file down trên trang chủ mongodb.org có tên mongodb-win32-x86_64-2.4.5
http://www.mongodb.org/downloads
### 1. 2.	Redis bản 32bit hoặc 64bit theo đúng hệ điều hành 
Bản này có thể lấy ở anh Công, hoặc Đức
Hiện tại đang dùng bản redis 2.4.5
### 1. 3.	Down 1 số file .dll
httpd.conf
httpd-vhosts.conf
php.ini
php_mongo-1.4.1-5.3-vc9.dll
php_redis.dll
### 1. 4.	Xampp phiên bản 1.7.7
### 1. 5.	2 folder code :
a.	Fun
b.	Sand-code
Hai bộ code này anh Hoàng đã up lên trên github có thể clone về máy.

## **Cài đặt:**
Link hướng dẫn tiếng anh:
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/
### Bước 0: Cài đặt xamp 1.7.7
### Bước 1: Copy 2 file:	
php_mongo-1.4.1-5.3-vc9.dll
php_redis.dll
cho vào trong thư mục : C:\xampp\php\ext
### Bước 2: 
1.	Thay thế httpd.conf vào trong thư mục C:\xampp\apache\conf
2.	 Thay thế php.ini vào trong thư mục C:\xampp\php
Chú ý: Nếu không thay thế chúng ta có thể thay đổi 1 số thông tin bên trong của thư mục đó.
1.	File httpd.conf : Chúng ta tìm đến dòng #LoadModule rewrite_module modules/mod_rewrite.so và bỏ dấu # đi.
2.	File php.ini : Chúng ta them hai dòng :
a.	extension=php_mongo-1.4.1-5.3-vc9.dll
b.	extension=php_redis.dl

### Bước 3: Copy file httpd-vhosts.conf vào trong thư mục C:\xampp\apache\conf\extra
Sau đó mở file đó ra và xem toàn bộ các dòng có từ C:/xampp/htdocs/.. xem đã đúng với thư mục htdocs trong máy mình không.
 

### Bước 4: Copy 2 thư mục fun và sand-core vào trong thư mục htdocs thông thường sẽ là C:/xampp/htdocs/ thư mục htdocs được tạo ra sau khi cài xampp.
### Bước 5: Sau khi download bản mongdb 32bit hoặc 64bit….
Chúng ta sẽ đổi tên thư mục đó mongodb-win32-x86_64-2.4.5  thành mongodb
Copy folder mongdb vào trong thư mục mình  muốn chạy ở đây sẽ cho vào trong ổ C:\ cho thống nhất (thuận tiện cho việc hướng dẫn cài đặt, chứ thư mục này có thể để trong ổ bất kỳ)
### Bước 6: Trong ổ C:\ tạo hai thư mục C:\data và C:\data\db
Nên dùng lệnh trong cmd để tạo 
md  data
md data\db
### Bước 7: Tạo thư mục log
	C:\mongodb\log (nên dùng lệnh md C:\mongodb\log)
Tạo logpath theo lệnh sau trong cmd
echo logpath=C:\mongodb\log\mongo.log > C:\mongodb\mongod.cfg
<Bước này chúng ta phải chạy bằng quyền adminstrator>
### Bước 8: Bắt đầu cài đặt mongodb theo lệnh sau trong cmd
C:\mongodb\bin\mongod.exe --config C:\mongodb\mongod.cfg --install
 Tiếp theo gõ lệnh net start MongoDB
 Để khởi động mongodb
### Bước 9: Trong services của windown (bật task manager chọn services)
Tìm đến Mongo DB chọn startup đến khi mục đó hiện running
### Bước 10: Chạy file redis-server.exe trong thư mục redis 32 bit hoặc 64 bit được chuẩn bị từ ban đầu.
### Bước 11: Thiết lập local
Vào trong file host trong thư mục : C:\Windows\System32\Drivers\etc
Thêm vào cuối file ba dòng ;
127.0.0.1       fun.local
127.0.0.1       funassets.local
127.0.0.1       sandassets.local
Chú ý: Nếu không thay đổi được thì chúng ta mở file đó như administrator để có thể sửa file.
### Bước 12: vào theo đường dẫn http://fun.local/ để chạy thử (chú ý là đã khởi động xampp)
### Bước 13: Sau khi chạy vào trong local fun.local chúng ta sẽ thấy trang web hiện ra.
Ban đầu chúng ta chưa có cơ sở dữ liệu vì vậy chúng ta vào trong đường link sau:
http://fun.local/sitex/init
để tạo tài khoản:
user: root
pass: 123
để login và thêm nội dung cho trang web.

## **Một số lỗi thường gặp khi cài đặt:**
### 0.	Thiếu file fun.phtml  do phần mềm diệt virus quét
### 1.	Khi chúng ta cài đặt ở bước số 7 chúng ta phải chạy câu lệnh đó với quyền là administrator.
### 2.	Khi chạy thông báo Error initializing redis: Can't connect to 127.0.0.1:6379
Là do chưa chạy file redis-server.exe
### 3.	Phải chạy trên http://fun.local/ chứ không chạy trên  http://localhost/fun
### 4.	Khi khởi động mongodb thì phát hiện lỗi: the process terminated unexpectedly error 1067 thì chúng ta phải vào trong C:/data/db xóa toàn bộ dữ liệu trong đó và khởi động lại là OK.
### 5. Khởi động apache không lên, có thể do mình đổi cổng Listen 80 -> 8080

