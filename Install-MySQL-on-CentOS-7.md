CentOS uses MariaDB as a drop-in replacement for MySQL.

1.  Install MySQL and its development libraries:

    `$ sudo yum install mariadb-server mariadb-devel`

1.  If MySQL is not started, start it with:
 
    `$ sudo systemctl start mariadb`

1.  Run the security script:

    `$ sudo mysql_secure_installation`
    
    ```
    Enter current password for root (enter for none): <enter>
    Set root password? [Y/n] y
    New password: <Pick a password>
    Re-enter new password: <Same again>
    Remove anonymous users? [Y/n] y
    Disallow root login remotely? [Y/n] y
    Remove test database and access to it? [Y/n] y
    Reload privilege tables now? [Y/n] y
    ```

1.  Enable MariaDB to start on boot:
  
    `$ sudo systemctl enable mariadb.service`



*For more: https://www.digitalocean.com/community/tutorials/how-to-use-mysql-with-your-ruby-on-rails-application-on-centos-7*