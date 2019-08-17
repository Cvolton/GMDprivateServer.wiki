Hello Geometry Dashers

EMREOYUN is here!

And there is Installiation Guide of GDPS!

Let's Start

# Setup #
This Category is divided for WebHostings and Dedicated Servers

## For WebHostings ##
1) Upload the files on your webserver via FTP or Upload button.
2) Import database.sql into your MySQL/MariaDB database.
3) Edit the connection info at /config/connection.php (Set server to localhost if you're using localhost database).
4) Edit the links in GeometryDash.exe (some are base64 encoded since 2.1, remember that)[Refer Here](https://github.com/Cvolton/GMDprivateServer/wiki/Creating-Windows,-Android-and-IOS-Apps).

## For Dedicated Servers ##
1) Login your Dedicated Server via mstsc(Microsoft Remote Desktop) or vmconnect.exe(Hyper-V Machine Connector) or other programs gived by your host.
2) Create a FTP server and upload your files or download files directly on your server.
***
3) This Section Divided for ISS(Windows Internet Services) and XAMPP Program. Continue which you're using...


### Using ISS ###
4) Move your files to C:\inetpub\wwwroot
5) Find MySQL server program and import database.sql
6) Edit the connection info at /config/connection.php (Set server to localhost if you're using localhost database).
7) Edit the links in GeometryDash.exe (some are base64 encoded since 2.1, remember that)[Refer Here](https://github.com/Cvolton/GMDprivateServer/wiki/Creating-Windows,-Android-and-IOS-Apps).
### Using XAMPP ###
4) Download XAMPP and install it
5) Move your fikes to C:\xampp\htdocs or [insert_here_your_xampp_installiation_location]\htdocs
6) Go to http://localhost/phpmyadmin on your Server
7) Import database.sql on your database.
8) Edit the connection info at /config/connection.php (Set server to localhost if you're using localhost database).
9) Edit the links in GeometryDash.exe (some are base64 encoded since 2.1, remember that)[Refer Here](https://github.com/Cvolton/GMDprivateServer/wiki/Creating-Windows,-Android-and-IOS-Apps).
***
# Any problems? #
Feel free to write "Issues" tab.

Thanks for reading.