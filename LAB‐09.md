### 🔥 Deliverable 9: Apache & Firewall – Tech Log

```markdown
# 🌐 Apache Installation & Firewall Configuration – Tech Log

## System Info
- Hostname: `web01-owen`
- OS: Red Hat-based Linux

---

## 📦 Apache Installation
```bash
sudo dnf install httpd -y



🔥 Firewall Configuration
Opened HTTP and HTTPS ports:
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload


Verified with:
firewall-cmd --list-all



⚙️ Service Management
Enabled and started Apache:
sudo systemctl enable httpd
sudo systemctl start httpd



🧾 Homepage Setup
Removed default welcome page:
sudo rm /etc/httpd/conf.d/welcome.conf


Created custom homepage:
echo "Welcome to web01-owen" | sudo tee /var/www/html/index.html



🐘 PHP Installation
Installed PHP and restarted Apache:
sudo dnf install php -y
sudo systemctl restart httpd


Created test file:
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php



🧪 Troubleshooting
- Apache test page didn’t load initially due to firewall misconfiguration
- Resolved by reloading firewall and verifying service status
- PHP page failed until Apache was restarted post-install

✅ Success
- Browser successfully loaded http://web01-owen
- Custom homepage and PHP info page rendered correctly

---

Let me know if you want help adding screenshots or formatting this into a GitHub Pages site. You're ready to submit these!

