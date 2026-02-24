### Scope
---
For this lab I will be modifying my webpage so I am bale to have two webpages on the same ip address! Pretty cool right! Lets get to it.
---
## Part 1 Vhosts
---
### Step 1 create a vhosts directory and subdirectories 
`mkdir /var/www/vhosts`
`cd vhosts`
(Now in /var/www/vhosts)
- `mkdir elijah.com`
  - `cd elijah.com`
    - `mkdir html`
      - `cd html` 
        - `vi index.html`

<img width="274" height="163" alt="{596EF735-6F62-41E8-9B20-57BC6203A17E}" src="https://github.com/user-attachments/assets/3683b328-b91e-4611-b2d2-f6fac4f63c65" />

- `mkdir gronlund.com`
  - `cd gronlund.com`
    - `mkdir html`
      - `cd html` 
        - `vi index.html`
<img width="272" height="162" alt="{6F05C3CF-9CC5-439C-979F-C286BFD7E7AF}" src="https://github.com/user-attachments/assets/48e6782e-4e53-4133-8635-563aaa3f1148" />

- This Should be what the new directory structure looks like 

<img width="142" height="134" alt="{D5C88513-721D-4C0B-9497-461A5D7B6296}" src="https://github.com/user-attachments/assets/1f044864-608f-45cc-b6d0-a2901f889fb4" />

---

### Step 2 Create Apache configuration file for Virtual Hots (elijah.com, and gronlund.com)

---

- Add the following content into `/etc/httpd/conf.d/gronlund.conf` 
- Apache will automatically load all conf files from the conf.d directory

```
<VirtualHost *:80>  (now it's 8008 or 8009) 
        DocumentRoot "/var/www/vhosts/your-last-name.com/html"
        ServerName lastname.com
        ServerAlias www.lastname.com

        <Directory /var/www/vhosts/lastname.com/html>
                AllowOverride All
                Options Indexes FollowSymLinks
                Require all granted
        </Directory>
</VirtualHost>
```
<img width="702" height="48" alt="{9F685F46-99D2-42C6-B137-7CAE6AB0BED0}" src="https://github.com/user-attachments/assets/5c806a31-df2b-4f74-87b3-6c9d57088872" />

---
- elijah.conf
<img width="348" height="160" alt="{C89E2B21-A736-4002-8385-91CC167D4E04}" src="https://github.com/user-attachments/assets/2d514b28-dd6a-46b2-8114-baad6e0d22da" />

---
- gronlund.conf
<img width="364" height="170" alt="{1180839E-0089-408D-BD33-9F35CD78E80C}" src="https://github.com/user-attachments/assets/7df2ff8e-f557-4fa8-ab66-3a6b87b35213" />

- Restart httpd 
- `systemctl restart httpd`

---
### Step 3 DNS Names

- On Kali open a command line 
- `cd /etc`
- `sudo vi hosts`

At the bottom of the file add ip address and hostname
```
192.168.x.x      first-name.com
192.168.x.x      last-name.com
```

<img width="378" height="218" alt="{8CE00AB5-39C7-4B20-BA10-D095E58AC345}" src="https://github.com/user-attachments/assets/529be986-d0c1-4af1-8f9c-3945ffdbd890" />

```
e.g.

> telnet 192.168.3.x 80
GET / HTTP/1.1
Host:lastname.com
(enter)
(enter)
```



