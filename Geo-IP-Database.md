Cryptopus includes GeoLite2 data created by MaxMind, available from [https://www.maxmind.com](https://www.maxmind.com). To use this Database a license is required. With this database Cryptopus can block IP's from unwanted country's. The license is freely available on the MaxMind Website. 


Once a license is acquired, the geo ip db can be installed with rake or automagically in Docker.

### Rake
1. `$ export GEO_IP_LICENSE_KEY=<license_key>`
1. `rake geo:fetch`

### Docker
1. Follow the [Docker wiki](https://github.com/puzzle/cryptopus/wiki/Docker)

### Whitelist
For the database to work properly country's have to whitelisted, otherwise all non internal IP's will be blocked.

1. `$ rails c`
1. `countrys =  Setting.find_by(key: 'general_country_source_whitelist')`
1. `countrys.value = ['CH']`
1. `countrys.save`