### ERD

This is an entity relationship diagram based on the cryptopus' database and models:

[![ERD](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/erd.png)](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/erd.png)

### Bachman notation

The Bachman notation is used in the ERD. Here's an example:

![](http://wc1.smartdraw.com/entity-relationship-diagram/img/bachman-style.jpg)

### Update ERD

1. Install rails-erd: [install guide](https://github.com/voormedia/rails-erd)
> (Important: rails-erd uses sextant, which is deprecated since Rails 5.1. To make it work, replace `before_filter` with `before_action` in `/home/__user__/.rvm/gems/ruby-2.5.7/gems/sextant-0.2.4/app/controllers/sextant/routes_controller.rb`

2. Type following command in cryptopus-root directory:  *erd --notation=bachman --filetype=png*

3. Move the picture to the cryptopus.wiki/img folder

