### AI lab 
<img width="630" height="626" alt="Screenshot 2024-12-09 030405" src="https://github.com/user-attachments/assets/04f7c5a1-f92a-4ddd-a879-4a8f0530a8f5" />


---

- In this Lab we were tasked with using one AI agent to help us make a certificate and keys for my web server as well as well as certificate authority and then implement them.

---

### The steps 

* Create keys for both hosts
* Set up Host 2 as a CA
* Generate a certificate request on the web server
* Transfer the request to the CA
* CA signs the certificate
* Transfer signed cert back to web server
* Display final files with cat

### Details

* Organization Name: Joyce310
* Organizational Unit: Joyce310
* Common Name: Joyce310
* NO passphrases
* Record the private key password

---
### Create CA Keys

- **(On Host 2 the CA)**

- `openssl genrsa -out /root/ca.key 4096`
  - This creates a private key for our certificate authority 
  - "openssl genrsa" Generates a RSA private key, 
  - "out /root/ca.key" is the location of the file, and '4096' is the size

### Create self Signed Cert

- `openssl req -new -x509 -days 3650 -key /root/ca.key -out /root/cacert.pem`
  - This takes our private key and creates a self signed cert
  - 'req -new` creates the new cert request
  - '-x509' outputs a self signed cert instead of request 
  - '-days 3650' valid for 10 years 
  - '-key /root/ca.key' use this private key 
  - '-out /root/cacert.pem' outputs the selg singed cert

- make sure to put in Joyce310 for Organization name, Unit Name, and Common Name 
- We not have the file `cacert.pem` located at `/root/cacert.pem` This is now our public cert 

---
### Create Web Server Keys and Certificate request 

- **(On Host 1 Web Server)**

- `openssl genrsa -out /root/websrv.key 2048`
  - same as CA howeve rthis is only 2048 bits, private key created `/root/websrv.key`
- `openssl req -new -key /root/websrv.key -out /root/websrv.csr`
  - uses web servers private key, outputs `/root/websrv.csr` 
  - when prompted enter 'Joyce310' for, Organization Name, Unit Name, and Common Name, leave challenge pass blank

---
### Transferring Certificate request to CA 

-( For warning I had a lot of trouble with this step. I tried to use scp in order to securly transfer the file over ssh however I could not since root log in was disabled. I tried to enable it but still had no luck with the file transfer so I simply copy and pasted it. ) 

- I used my Kali VM in order to SSH, into both the CA and the Web Server. Then I copy and pasted the cert request over onto the CA 

- `sudo cat /root/websrv.csr` Copy the contents of this file into an identical one on the CA  `sudo vi /root/websrv.csr`

- Then on the CA I Signed the cert using the new copied over file,

- `openssl x509 -req -in /root/websrv.csr -CA /root/cacert.pem -CAkey /root/ca.key -CAcreateserial -out /root/websrv.crt -days 365`
  - '-in /root/websrv.csr' the request file 
  - '-CA /root/cacert.pem' is CA self signed certificate
  - '-CAkey /root/ca.key' CA private key
  - '-CAcreateserial' create CA serial number file
  - 'out /root/websrv.crt' Output the signed certificate 
- new file created `/root/websrv.crt`

- Then again use kali VM to copy the new certificate over 
- On CA `sudo cat /root/websrv.crt` copy all of the contents over to the Webserver `sudo vi /root/websrv.crt` 
- then make sure to verify the files are present 
- On CA
  - `ls -l /root/ca.key /root/cacert.pem /root/websrv.csr /root/websrv.crt`
- On Web Server 
  - `ls -l /root/websrv.key /root/websrv.crt`

--- 

##Setting up our webserver with HTTPS

- Start by copying the files to the the following directory 
- `cp websrv.crt /etc/pki/tls/certs`
- `cp websrv.key /etc/pki/tls/private`
- We are also going to move over our CA Certificate 
  - `sudo cat /root/cacert.pem` on CA 
  - `sudo vi /root/server-chain.crt` on Web Server
- We are also going to move it on the web server to the proper directory and give it the right perms
  - `sudo cp /root/cacert.pem /etc/pki/tls/certs/`
  - `sudo chmod 644 /etc/pki/tls/certs/server-chain.crt`

- Then we have to install mod-ssl for our appache server 
- `yum -y install mod_ssl`
- Once that is done we are going to edit the SSLconf file

---
## Editing Configs 

- `sudo vi /etc/httpd/conf.d/ssl.conf`
- Edit these files 

<img width="749" height="386" alt="image" src="https://github.com/user-attachments/assets/1e4d72cc-ed64-47f0-a07a-dcb8d69f7ae3" />

- test the file to make sure you have no syntax errors 
- `sudo httpd -t`
- once thats done open the firewall and restart apache 
```
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

sudo systemctl restart httpd
sudo systemctl status httpd 
```

- Then you should be all good!

