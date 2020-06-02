## What Cryptopus does to improve Security

To ensure Security, which is the most important quality for Cryptopus, many methods and techniques are employed on different layers to maximize the protection of your data.

### Rails Security Mechanisms
Rails itself offers many security measures. ([Security of Ruby On Rails](https://guides.rubyonrails.org/security.html))
* **Roles**: an internal policy system manages the access rights of the different user roles like admins/config-admins and normal users
* **Reset Session Fixation**: After 5 minutes the user is automatically logged out and the session is destroyed.
* **CSRF Protection**: Cross-Site Request Forgery attacks are averted by using unique tokens.
* SessionStorage instead of LocalStorage is used

### Country Filter
Cryptopus offers the possibility to white-list countries by IP addresses and block access from other addresses.

### Anti-Brute Force
Cryptopus notices and locks an account that attempts to login by brute-forcing a password. The lock-time increases exponentially with the number of login attempts and can be unlocked by an admin.

### HTTPS Security Mechanisms
* **Content Security Policy** is a HTTPS feature and detects and mitigates certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement to distribution of malware. CSP can control content like scripts or style-sheets to be not defined inline and can restrict the sources of included content to trusted sites.

* **HTTPS is always enforced**



## What you can do to improve Security

A very important part in security lies in you and how you set up and use Cryptopus. 
Take note of following points where you can further increase the security of your content.

* **Password Policy**:
Really do give time and thought for setting a good and secure password. The random password generator is recommended.

* **Internal Access Only**:
If possible do consider to limit access to your internal network only. Increase security immensely by not even exposing your service to the internet, if not necessary.

* **WAF**: It is recommended to have a Web Application Firewall that monitors, filters and blocks malicious access attempts before even reaching your service.

* **Server Admin Access**: Restrict access to server admin rights, like changing the database, such that only the people that are supposed to are able to make such actions.