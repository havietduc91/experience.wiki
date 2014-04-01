Cách cài đặt server ảo ví dụ: fun.local, rockmong.local.....
Ta sẽ làm như sau:

Bước 1: thiết lập việc trỏ từ localhost/rockmongo => rockmongo.local

Vào trong file httpd-vhost.conf ở trong thư mục xampp/apache/conf/extra
    thư mục này dùng đê khai báo 1 số server ảo để sử dụng trong trang web

    Ta thấy có một vài ví dụ như sau:

     <VirtualHost *:80>
        ##ServerAdmin postmaster@dummy-host2.localhost
        DocumentRoot "C:/xampp/htdocs/question"
        ServerName question.local
        <Directory "C:/xampp/htdocs/question">
            Options Indexes FollowSymLinks Includes ExecCGI
            AllowOverride All
            Order allow,deny
            Allow from all
        </Directory>
        #ServerAlias question.local
        ##ErrorLog "logs/dummy-host2.localhost-error.log"
        ##CustomLog "logs/dummy-host2.localhost-access.log" combined
    </VirtualHost>    

   Ở documentRoot và Directory chính là thư mục ban đầu của mình: thư mục mình sẽ lưu trữ nội dung mà mình muốn chuyển host ảo.
    Ở trong phần servername và serverAlias là phần host ảo mà chúng ta muốn đặt.

Bước 2: Thiết lập host ảo trong file host trong C:\Windows\System32\Drivers\etc
ta sẽ thiết lập host ảo rockmongo.local bằng cách khai báo :
       127.0.0.1       rockmongo.local
    Chú ý: Giới thiệu luôn về cài đặt rockmongo:

    Bước 1: Download thư mục rockmongo tại đường dẫn sau: 

        http://rockmongo.com/downloads down phiên bản mới nhất (vì không liên kết với bản cài nào khác nên không yêu cầu về phiên bản)

Sau khi download về ta giải nén và cho vào thư mục C:\xampp\htdocs\

    Bước 2: tạo host ảo rockmongo.local như ở trên 

Chú ý: Theo các hướng dẫn thì chúng ta không cần tạo host ảo mà chạy luôn với link:
http://localhost/rockmongo/index.php
nhưng do trang mình cài fun cũng thiết lập host ảo nên chúng ta phải thiết lập tất cả các host ảo mà không sử  dụng được localhost nữa.

    Bước 3: Chạy rockmongo theo địa chỉ sau:
http://rockmongo.local/index.php?action=admin.index
hoắc :
http://rockmongo.local/

ban đầu chúng ta đăng nhập tài khoản:
user: admin (mặc định)
pass: admin (mặc định)


