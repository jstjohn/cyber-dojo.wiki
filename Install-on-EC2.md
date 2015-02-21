Welcome to the cyber-dojo wiki!

0. `sudo apt-get update`
1. `sudo apt-get install git`
2. enable ssh forwarding so the AWS instance gets my ec2 pem https://developer.github.com/guides/using-ssh-agent-forwarding/
3. add my ec2 pem to github
4. checkout the code into the repo `git clone git@github.com:jstjohn/cyber-dojo.git`
5. `sudo apt-get install ruby-railties-3.2`
6. `sudo apt-get install docker.io`
7. `sudo gem install bundler`
8. `sudo apt-get install ruby-dev`
8. `sudo apt-get install make`
9. `sudo apt-get install zlibc zlib-bin zlib1g-dev`
10. `sudo apt-get install build-essential`
11. `sudo apt-get install libsqlite3-dev sqlite3`
8. `bundle install`
9. `mkdir -p /var/www/cyber-dojo`
9. do http://blog.cyber-dojo.org/2014/09/setting-up-your-own-cyber-dojo-server.html
10. `sudo docker pull cyberdojo/scala-2.9.2_scalatest` #part of the above
11. do https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#_deploying_a_rack_based_ruby_application
13. Add `[user]` gitconfig section to `/etc/gitconfig` otherwise commits do not work for the www-data user who is running passenger.

Note that with the following apache config, and using the ubuntu passenger install guide, the site just runs, you don't have to run ruby yourself.

My apache site file:

```
>cat /etc/apache2/sites-enabled/000-default.conf 
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	#ServerName www.example.com

	ServerAdmin jstjohn@drivergrp.com
	ServerName www.scalapuzzle.com
	DocumentRoot /var/www/cyber-dojo/public
	<Directory /var/www/cyber-dojo/public>
		Allow from all
		Options -MultiViews
		Require all granted
	</Directory>
	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```


I probably re-ran the `setup_turnkey_server.sh` a good number of times to make sure permissions were good etc.

Here is my `passenger.conf`

```
> cat /etc/apache2/mods-enabled/passenger.conf 
### Begin automatically installed Phusion Passenger config snippet ###
<IfModule mod_passenger.c>
  PassengerRoot /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini
  PassengerDefaultRuby /usr/bin/ruby
  PassengerMaxPoolSize 6
  PassengerPoolIdleTime 0
  PassengerMaxRequests 1000
  PassengerUserSwitching on
  PassengerDefaultUser www-data
  PassengerDefaultGroup www-data
</IfModule>
### End automatically installed Phusion Passenger config snippet ###
```