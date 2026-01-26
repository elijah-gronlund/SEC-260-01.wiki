## First Step

---

- The first steps of this lab are to get into our Rocky VM, and create a new user, as well as give them permission. Do this via the following code
- `sudo useradd -m YourFirstName && sudo passwd YourFirstName` (This adds a new user & passwd)
- `sudo usermod -aG wheel YourFirstName` (This adds the account to the wheel group)
- Next make sure to change root password `sudo passwd root`
- Then make sure to set your hostname `sudo hostnamectl set-hostname YourLastNameVM`

---

### Apache Set up

---

- Via the command line, `ip addr` to confirm you hvae a non loopback ipv4, or you can use  `hostname -i`
- Then make sure to ping google to ensure that you have no packet loss `ping -c1 google.com`
- Now install Apache `dnf install -y httpd`
- then we have to enable the http daemon so it starts on boot && start the appache service and checks it, all via a one liner. `sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i "active"`
- Now wes have to let HTTP through out firewall `sudo firewall-cmd --permanent -add-port=80/tcp`
- reload the firewall `sudo firewall-cmd --reload
- Make sure to verify its open `sudo firewall-cmd --query-port=80/tcp (Should return yes)

---
### Testing your server

---

1.