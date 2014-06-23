1. install rbenv and ruby-build
``` sh
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

2. update .bashrc
``` sh
export PATH=$HOME/.rbenv/bin:$PATH
eval "$(rbenv init -)"
```

3. install ruby and make it the default
``` sh
$ rbenv install 2.0.0-p481
$ rbenv global 2.0.0-p481
```

4. install bunder
``` sh
$ gem install bundler
```

5. setup new capistrano installation
``` sh
$ mkdir -p /pub/capistrano/shared/config
$ ~/bin/update_config.sh
```

6. reinstall passenger
``` sh
$ gem install passenger
$ rbenv rehash
$ passenger-install-apache2-module
```

7. update /etc/httpd/conf.d/passenger.conf
``` sh
LoadModule passenger_module /home/conan/.rbenv/versions/2.0.0-p481/lib/ruby/gems/2.0.0/gems/passenger-4.0.45/buildout/apache2/mod_passenger.so
<IfModule mod_passenger.c>
PassengerRoot /home/conan/.rbenv/versions/2.0.0-p481/lib/ruby/gems/2.0.0/gems/passenger-4.0.45
PassengerDefaultRuby /home/conan/.rbenv/versions/2.0.0-p481/bin/ruby
</IfModule>
```