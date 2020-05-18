## What Cryptopus does to improve Security

To ensure Security, which is the most important quality for Cryptopus, many methods and techniques are employed on different layers to maximize the protection of your data.

### Rails Security Mechanisms
[Security of Ruby On Rails](https://guides.rubyonrails.org/security.html)

Rails itself offers many security measures. SessionStorage instead of LocalStorage is used, an internal policy system manages the access rights of the different user roles, ...wip

### Country Filter
Cryptopus offers the possibility to white-list countries to block access from any not white-listed location.

### Anti-Brute Force
Cryptopus notices and locks an account that attempts to login by brute-forcing a password. The lock-time increases exponentially with the number of login attempts and can be unlocked by an admin.

### HTTPS Security Mechanisms
**Content Security Policy** is a HTTPS feature and detects and mitigates certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement to distribution of malware. CSP can control content like scripts or style-sheets to be not defined inline and can restrict the sources of included content to trusted sites.

**Security Cookies** ...wip

## What you can do to improve Security

An application can only be so safe, when not applied correctly by the user.
To further increase security, following points are recommended.

### Password Policy
Really do give time and thought for setting a good and secure password. For accounts, do use the random password generator, so you never actually need to see it.

### Internal Access Only
If possible do consider to limit access to your internal network only. Increase security immensely by not even exposing your service to the internet, if not necessary.

### WAF
It is recommended to have a Web Application Firewall that monitors, filters and blocks malicious access attempts before even reaching your service.

### Restrict Server Admin Access
...wip