1. sudo apt-get update 
2. sudo apt-get install vsftpd
3. Backup the original Config Filesudo cp /etc/vsftpd.conf /etc/vsftpd.conf.orig
4. Create FTP user
sudo adduser UserName
5. Create the ftp folder, set its ownership, and be sure to remove write permissions with the following commands:

sudo mkdir /home/UserName/ftp 
sudo chown nobody:nogroup /home/UserName/ftp 
sudo chmod a-w /home/UserName/ftp

6. create the directory where files can be uploaded and assign ownership to the user:
sudo mkdir /home/UserName/ftp/files 
sudo chown UserName:UserName /home/UserName/ftp/files

From <https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04> 

7. Verify the folder permission
sudo ls -la /home/UserName/ftp






Start/Restart/Stop the Service
START: sudo systemctl start vsftpdSTOP: sudo systemctl stop vsftpd
RESTART: sudo systemctl restart vsftpd
