## MOD EVASIVE 

- This lab will be all about Mod evasive this service can help protect against ddos attacks 


### Step 1

First thing we need to do is install Mod_evasive This is the new install since it is no longer in the EPEL repository 

`sudo dnf install https://pkgs.sysadmins.ws/el9/modular/x86_64/httpd/mod_evasive-1.10.1-33.el9.x86_64.rpm` 

After that we can check to make sure it was installed 

`ls -al /etc/httpd/conf.d/mod_evasive.conf`

Now we have to check our conf file to make sure it will load with apache 

<img width="646" height="783" alt="image" src="https://github.com/user-attachments/assets/a42df20a-0279-4bd4-8e8b-15a7091f45a0" />

then we have to make sure we have to look for `evasive20_module (shared)`

`sudo  httpd -M | grep evasive` And if you see it then restart apache `sudo systemctl restart httpd`

- Now we are going to test mod evasive for this we need to install something called perl 

