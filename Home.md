**Hướng dẫn cài đặt mongodb để chạy trang fun.local **
Ngày cài đặt : 23/7/2013
## **Chuẩnbị:**
### 1. 1.	Download mongodb đúng với phiên bản hệ điều hành 64bit, 32bit 
[mongodb 2.6](https://fastdl.mongodb.org/win32/mongodb-win32-x86_64-2008plus-2.6.5-signed.msi)
### 1. 2.	Redis bản 32bit hoặc 64bit theo đúng hệ điều hành 
[redis 2.8 stable](http://download.redis.io/releases/redis-2.8.17.tar.gz)
### 1. 3.	Down 1 số file .dll là thư viện hỗ trợ phpdriver cho mongodb và redis
php_mongo-1.4.1-5.3-vc9.dll
php_redis.dll
[Download trọn bộ các file DLL , http...](https://www.mediafire.com/?a7a7xx0x3ul8seb)
### 1. 4.	Xampp phiên bản 1.7.7 - bắt buộc phải cài 1.7.7
[Download tại đây](http://sourceforge.net/projects/xampp/files/XAMPP%20Windows/1.7.7/)
### 1. 5.	Clone code dự án fun và sand-core về máy
Thực hiện bước này sau khi đã cài đặt thành công XAMPP ở bước 4.
5a. Cài đặt github cho windows
[Download github và xem hướng dẫn tại đây](https://windows.github.com/)
5b. thư mục clone về đặt trong thư mục "C:/xampp/htdocs"
a.	Fun
b.	Sand-code

## **Cài đặt:**
### Bước 0: Cài đặt xamp 1.7.7 , cứ next đến khi xong.
### Bước 1: Copy 2 file:	
    `php_mongo-1.4.1-5.3-vc9.dll`,`php_redis.dll`
cho vào trong thư mục : "C:\xampp\php\ext"
### Bước 2: 
1.	Mở file "C:/xampp/php/php.ini" , chèn thêm 2 dòng vào đầu file
    `extension=php_mongo-1.4.1-5.3-vc9.dll`,`extension=php_redis.dll`
2.	File httpd.conf trong "C:/xampp/apache/conf/httpd.conf": Chúng ta tìm đến dòng #LoadModule rewrite_module modules/mod_rewrite.so và bỏ dấu # đi.

### Bước 3: Copy file httpd-vhosts.conf (file này có trong thư mục download tổng hợp bên trên) vào trong thư mục C:\xampp\apache\conf\extra
Sau đó mở file đó ra và xem toàn bộ các dòng có từ C:/xampp/htdocs/.. xem đã đúng với thư mục htdocs trong máy mình không. ( ví dụ C:/xampp/htdocs/fun )
 

### Bước 4: Copy 2 thư mục fun và sand-core vào trong thư mục htdocs thông thường sẽ là C:/xampp/htdocs/ thư mục htdocs được tạo ra sau khi cài xampp.
### Bước 5: Cài đặt mongoDB
    Copy thư mục vừa giải nén vào ổ “ C:/ ” và đặt tên là “ mongodb-2.6.1 ”
    Tạo thư mục chứa database
    C:/data
    C:/data/db
    Trỏ đường dẫn của mongoDB đến data/db ( đường dẫn thư mục database)
    echo dbpath=C:/data/db >> C:/mongodb-2.6.1/mongod.cfg
    Tạo thư mục “ mongolog” tại ổ “ C:/ ” rồi set đường dẫn thư mục log vào mongo.cfg
    echo logpath=C:/mongolog/mongo.log > C:/mongodb-2.6.1/mongod.cfg
    Chạy lệnh sau để cài đặt service
    C:/mongodb-2.6.1/bin/mongod.exe --config C:/mongodb-2.6.1/mongod.cfg  –install
    "C:\ mongodb-2.6.1\bin\mongod.exe " --config "C:\ mongodb-2.6.1\mongod.cfg" --install
    `Start mongodb
    net start MongoDB
    Stop mongodb
    net stop MongoDB`
    Gỡ bỏ mongodb
    "C:/mongodb-2.6.1/bin/mongod.exe" --remove

Lỗi thường gặp với mongodb
Không khởi động được mongodb
Xóa file mongo.lock ở trong thư mục chứa database C:/data/db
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
### 5. Không khởi động được mongoDB ở service 
      + Có thể do tạo sai tên thư mục logs, là logs chứ không phải log

Các bước khắc phục: http://stackoverflow.com/questions/4661670/cannot-start-mongodb-as-a-service
I suggest extracting the Mongo installation to c:\mongodb.

Create the c:\mongodb\logs and the c:\mongodb\data\db directories.

Then browse the the c:\mongodb\bin directory and run the following to remove the service (if you've installed it!):

mongod --remove

Then install the service, specifying the log and data directories:
mongod --logpath c:\mongodb\logs\mongo.log --dbpath c:\mongodb\data\db --directoryperdb --install

Finally enter comandline : net start MongoDB
