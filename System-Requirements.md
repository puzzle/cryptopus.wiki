### Install the database and dependencies using this command:
`sudo apt-get install sqlite3 mysql-client libmysqlclient-dev libqtwebkit-dev`


### Install RVM (Ruby Version Manager):

Get the current gpg-key from [rvm.io](https://rvm.io) 
and replace XYZ in the following command with the key:

`gpg --key-server hkp://keys.gnupg.net --recv-keys XYZ`

`\curl -sSL https://get.rvm.io | bash -s stable`
`source /home/sascha/.rvm/scripts/rvm`

Should you require more information regarding RVM visit [rvm.io](https://rvm.io).


### Install Ruby and the Ruby-Bundler:
`rvm install 2.2.6`
`gem install bundler`
