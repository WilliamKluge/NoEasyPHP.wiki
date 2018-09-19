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

# Creating New Accounts for the Database
1. Enter phpMyAdmin
2. Select the "User Accounts" tab
3. Click "Add User Account"
4. Enter the information for the new account
5. Grant privileges as needed (for an admin account, just check all)
6. Click "Go" in the bottom right corner of the page

# Using a Different Tool
If you want to connect to a different DB development environment (I highly recommend Datagrip by Jetbrains) all you need to do is enter the information for your database in the environments connection settings. In Datagrip you would do this by following these steps:
1. Click the + button located near the top left of your screen and select Data Source > MariaDB
2. Enter the your login information (you should create a new account for this)
3. Test the connection. Assuming it works, click "OK" and you're done

# Connecting to a Docker Container's DB on a Machine with other Local Databases
Many developers already have a database running on their machine. You don't need to uninstall or turn this off, we just have to change the configuration a bit.
1. Open your .env file with the editor of your choice
2. Look for the line that has the variable `HOST_PORT_MYSQL`
3. Change the value of `HOST_PORT_MYSQL` from 3306 to a port of your choosing (I used 3307)
4. Save your .env file
5. In your tool's connection settings, change the port your using to 3307 (or whatever you changed the port to in your .env file)
That's all there is to it! Now your environment is completely set up to use Devilbox!