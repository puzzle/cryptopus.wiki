If you have a mock buildserver you can build an RPM of cryptopus with
the script in the config/rpm directory

`BUILD_NUMBER=1 config/rpm/build_rpm.sh`

You can integrate this in Jenkins if you want. This RPM can then be
deployed with the Puppet Manifests found here:

`http://puppet-modules.git.puzzle.ch/?p=module-rubyapps.git`

This Puppet class automaticaly deploys the vhost configuration including
environment variables needed for the database.