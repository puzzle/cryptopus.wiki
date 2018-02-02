1. Change the file `/config/database.yml` like this:

In `base: &generic`: 

* replace 'sqlite3' with 'mysql2'

* remove timeout: 5000

* add reconnect: false
* username: your_mysql_username
* password: your_mysql_password

Additionally, change the name of the database used to what you want to call your local database (no link needed).

***


2. Run `rake db:create` `rake db:setup`
