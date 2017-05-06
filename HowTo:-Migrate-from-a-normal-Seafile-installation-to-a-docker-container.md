### (work in progress - not working properly / Use at your own risk / not ready for productive environments)

## 1. Step - Make sure your Seafile-Docker Container is up and working properly

    sudo git clone https://github.com/haiwen/seafile-docker.git /var/seafile/
    cd /var/seafile/
    
    sudo cp samples/server.conf bootstrap/bootstrap.conf
    # Edit the options according to your use case
    sudo vim bootstrap/bootstrap.conf
    
    sudo ./launcher bootstrap
    sudo ./launcher start

##  2. Step - MySQL: Choose your way to go

### 1. Option: Map MySQL-Port 3306 to Docker Container

### 2. Option: Use /var/lib/mysql as a persistent Volume

Backup your existing MySQL-directory

    sudo mkdir -p /backup/seafile-migration/
    sudo cp -R /var/lib/mysql /backup/seafile-migration/ 

Change username and password in

    shared/seafile/conf/ccnet.conf
    shared/seafile/conf/seafile.conf
    shared/seafile/conf/seahub_settings.py
   

## 3. Step - Seafile-Data Migration


