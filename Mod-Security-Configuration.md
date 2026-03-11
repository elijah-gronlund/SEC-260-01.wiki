### PAIN 


- I have heard this lab is evil we shall see how evil it is 

---

### Part 1 Mod Security 

## Step 1 I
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

