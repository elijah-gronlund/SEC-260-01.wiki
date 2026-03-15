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

`sudo yum install -y perl`

This should be installed in the following location: /usr/share/doc/mod_evasive/test.pl

now we can test mod evasive the output of this command, should read `HTTP/1.1 403 Forbidden`

`sudo perl /usr/share/doc/mod_evasive/test.pl`

What this script does it it makes 100 requests to the web server the 403 response code indicates access is denied by the web server.

---

- Troubleshooting 

"NOTE: If you are receiving 400 Bad Requests - that may be because the Apache server is expecting a host header. The test.pl script may have an issue on some versions of Apache due to Carriage Return/New line syntax. Changing “/n/n” in script to “/r/n/r/n” should fix it. Can also update to HTTP/1.1 by adding Host Header to HTTP request in script “...HTTP/1.1\r\nHost:test.co\r\n\r\n”"

<img width="609" height="335" alt="image" src="https://github.com/user-attachments/assets/a5ebffbd-1fe9-40be-9e78-606a99ee1ce8" />


- Mod_evasive customization 

Mod evasive can be customized in its conf file located at /etc/httpd/conf.d/mod_evasive.conf

In this file there is a DOSPageCoun, this sets a threshold of how many times an IP can load a singl page during the DOSPageInterval, this default count is 2.

- We are going to change the DOSPageInterval from 1 second to 20 seconds

Then we can restart apache `sudo systemctl restart httpd`

now on kali reload your webpage a few times, this should result in a Forbidden (403) 

<img width="568" height="78" alt="image" src="https://github.com/user-attachments/assets/5b6d2ded-4e54-42c5-9fb1-8a3435de44b7" />

