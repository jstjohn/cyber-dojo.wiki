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
12. `sudo ./script/rails server -p 80`
13. Add `[user]` gitconfig section to `/etc/gitconfig` otherwise commits do not work for the www-data user who is running passenger.