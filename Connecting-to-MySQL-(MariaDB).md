# Introduction
This page will walk through how to connect to the MySQL database running on your machine in Docker. This guide assumes that you already have Docker and Devilbox setup and running.

# Connecting to MySQL
1. Make Sure MySQL is Running
Check your Devilbox homepage to make sure everything is running. Your page should look like the picture below, but you may have more items listed. So long as the items on this picture are also on your screen, then you're all set to continue.
![Devilbox homepage showing MariaDB running](https://github.com/WilliamKluge/NoEasyPHP/blob/master/images/devilbox-home-healthy.png)
2. Go to phpmyadmin
On the home page of Devilbox (`127.0.0.1`), look under the Tools section and select phpMyAdmin.
3. Enter the login information for MySQL
By default this is just "root" with no password required.
If you get an error about security, add `https://` to the start of the URL you are currently on. If your web browser gives you an warning, just proceed to the site.

# Using phpMyAdmin
To run SQL scrips on your database, just click on the SQL tab.
![Shows where to click in phpMyAdmin to run SQL](https://github.com/WilliamKluge/NoEasyPHP/blob/master/images/phpmyadmin-sql-editor.png)