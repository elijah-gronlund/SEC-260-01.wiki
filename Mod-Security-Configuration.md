### PAIN 


- I have heard this lab is evil we shall see how evil it is 

---

## Part 1 Mod Security 

### Step 1 I
- I have heard this lab is evil we shall see how evil it is 

---

### Part 1 Mod Security Installation 

`sudo yum install mod_security -y`

<img width="642" height="129" alt="image" src="https://github.com/user-attachments/assets/e004eee2-729e-4f3e-9976-698664087caf" />

- Now check to make sure that the configuration file generated with the default set of rule. This configuration fille will be located inside the Apache custom modules folder "/etc/httpd/conf.d/mod_security.conf"

```
cd /etc/httpd/conf.d

ll mod_security.conf

sudo httpd -M | grep security

```

<img width="703" height="176" alt="image" src="https://github.com/user-attachments/assets/dd4940c7-86e4-4a0f-9c3d-0ff4079cbfef" />


Now we can restart apache 

`sudo systemctl restart httpd`, and use `sudo systemctl status httpd` to check its status and make sure its running

Now check the logs to make sure that mod security configured on restart 

<img width="1243" height="401" alt="image" src="https://github.com/user-attachments/assets/79618262-3570-476b-ac01-ae9a4cf1af8e" />


Then we can check out Mod security coinfiguration in order to find the path of the folder containing activated rules.

<img width="855" height="352" alt="image" src="https://github.com/user-attachments/assets/32ea1206-b8fe-4364-91d1-7901d78efedd" />

Then we can install the core ruleset configurations. 

```
sudo yum -y install mod_security_crs 
sudo systemctl restart httpd
```

if everything worked correctly make sure with the following commands

```
sudo ls /etc/httpd/modsecurity.d/activated_rules
sudo ls /var/log/httpd
```


