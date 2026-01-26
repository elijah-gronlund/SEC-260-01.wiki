- In this lab I have to edit the default port so that it is bale to travel through port 8008 instead of 80
- I found the commands to do this at the following website
- https://monovm.com/blog/changing-the-apache-port-in-centos/ 
- Make sure to either be a privileged user or root and run 
`sudo vi /etc/httpd/conf/httpd.conf` 
     - Scroll till you see "Listen 80" and change it to "Listen 8008"