## Windows
_Let's not go there._

## Apple/OSX

### Install Command Line Tools
For Snow Leopard (10.6): use [OS X GCC
Installer](https://github.com/kennethreitz/osx-gcc-installer/).

For Lion (10.7) or Mountain Lion (10.8): use [Command Line Tools for
XCode](https://developer.apple.com/downloads/index.action).

For Mavericks (10.9): run `sudo xcodebuild -license` and follow the instructions
to accept the XCode agreement.  Then run `xcode-select --install` in your
terminal and then click "Install".

[XCode Command Line Tools Homebrew Compatibility Chart](https://github.com/mxcl/homebrew/wiki/Xcode)

### Setup Ruby/Rails (OSX)
1. Install [homebrew](http://mxcl.github.com/homebrew/)

    ``` sh
    $ curl https://raw.github.com/mxcl/homebrew/go > homebrew.rb
    $ ruby homebrew.rb
    ```

1. Install automake

    ``` sh
    $ brew install automake
    ```

1. Install [RVM](https://rvm.io/rvm/install/)

    ``` sh
    $ curl -L https://get.rvm.io > rvm.sh
    $ sh rvm.sh
    ```

1. Start RVM
   ``` sh
   $ source /Users/<username>/.rvm/scripts/rvm
   ```

1. Install Ruby 1.9.3 and set as default

    ``` sh
    $ rvm get head && rvm reload
    $ rvm install 1.9.3
    ```

1. Confirm Ruby 1.9.3+ is default ruby

    ``` sh
    $ rvm list default
    ```

    _If the version shown is **not** 1.9.3+, set default directly. [More information about RVM defaults...] (https://rvm.io/rubies/default/)_

    ``` sh
    $ rvm --default use 1.9.3
    ```

1. Install Rails 3.2.13+ (and confirm version)

    ``` sh
    $ gem install rails -v ">=3.2.13"
    $ rails -v
    ```

### Prerequisites (confirm all commands below return correct versions)
* Ruby 1.9.3+ ```$ ruby -v```
* Rails 3.2.13+ ```$ rails -v```
* git ```$ git --version```
* [node](http://nodejs.org/)([on github](https://github.com/42dev/bower-rails))

### Check out DAMSPAS from GIT
1. Clone Project: ```git clone https://github.com/ucsdlib/damspas.git```
2. Open Project: ```cd damspas```
3. Check out develop branch: ```git checkout develop```
4. Copy DB Sample: ```cp config/database.yml.sample config/database.yml```
5. Copy Fedora Sample: ```cp config/fedora.yml.sample config/fedora.yml```
6. Copy Solr Sample: ```cp config/solr.yml.sample config/solr.yml```
7. Copy Secret Token Sample: ```cp config/initializers/secret_token.rb.sample config/initializers/secret_token.rb```
    Edit ```config/initializers/secret_token.rb``` and replace the long hex string with a new random string (you can generate a new random key with ```rake secret``` or ```openssl rand 64 -hex```).
8. Open config/fedora.yml, copy gimili URL to development and test URL (if not runnning DAMS Repo locally)
9. Open solr.yml, copy gimili URL to development URL and test URL (if not running DAMS REPO locally)
10. Install gems: ```bundle install```
    For RHEL, need to install packages: automake, gcc-c++, libxml2-devel, libxslt-devel, sqlite-devel.
11. Update DB: ```bundle exec rake db:migrate```

### Running DAMS PAS

#### WEBrick

The simplest Rails server is the built-in WEBrick.  Just run:

``` sh
$ rails s
```

And DAMS PAS will be available at http://localhost:3000/

WEBrick has some limitations, in particular it's single-threaded, slow and can't handle streaming large files.

#### Unicorn

For a faster, multi-threaded webserver that can handle large files, Unicorn is almost as easy:

``` sh
$ unicorn -p 8081
```

This will run DAMS PAS at http://localhost:8081/ -- you can specify any port you like, but the default port (8080) is also the default port for Jetty and Tomcat, so you probably need to specify something.

#### Passenger

Production deployment is typically done using Passenger (mod_rails) paired with Apache or Nginx.  This is more complicated to setup, but has the advantage of using the same stack in all environments and being able to use the same configuration.

1. Install or enable Apache.  On MacOSX 10.8 (Mountain Lion), this has been removed from the System Preferences Sharing panel, but can be done using the command line:

    ``` sh
    $ sudo defaults write /System/Library/LaunchDaemons/org.apache.httpd Disabled -bool false
    ```

2. Install Passenger gem:

    ``` sh
    $ gem install passenger
    ```

3. Install cURL development headers (needed by RHEL):

    ``` sh
    $ sudo yum install curl-devel
    ```

4. Install Apache module:

    ``` sh
    $ passenger-install-apache2-module
    ```

5. Configure Apache, taking the configuration directives from the module install output, and placing them in a file that will be loaded by Apache.  In MacOSX, the file should be in ```/etc/apache2/other/```, in RHEL, it should be in ```/etc/httpd/conf.d/```.  This should be named something ```passenger.conf``` and look like:

    ```
    LoadModule passenger_module /home/escowles/.rvm/gems/ruby-1.9.3-p374/gems/passenger-3.0.19/ext/apache2/mod_passenger.so
    PassengerRoot /home/escowles/.rvm/gems/ruby-1.9.3-p374/gems/passenger-3.0.19
    PassengerRuby /home/escowles/.rvm/wrappers/ruby-1.9.3-p374/ruby
    PassengerBufferResponse off # disable buffering to allow streaming large files
    <Directory /var/www/html/dams>
      Allow from all
      Options -MultiViews
      RackBaseURI /dams
      RailsEnv "development"
    </Directory>
    ```

6. Omniauth ignores the ```RackBaseURI```, so you may want to rewrite the authentication callback URLs without the RackBaseURI:

   ```
   RewriteEngine On
   RewriteLog /var/log/apache2/rewrite.log
   RewriteLogLevel 9
   RewriteCond %{REQUEST_URI} /users
   RewriteRule ^/users(.*) /dams/users/$1 [P,L]
   ```

6. Create a symlink from the web space to the ```public``` directory of DAMS PAS:

    ``` sh
    $ cd /var/www/html
    $ ln -s /pub/hydration/public dams
    ```

    On MacOSX, the web root will be in /Library/WebServer/Documents by default.

7. Restart Apache:

    ``` sh
    $ sudo apachectl restart
    ```

    DAMS PAS will be available at http://localhost/dams/

## Upgrading to Ruby 2.0 / Rails 4.0:
1. Install Ruby 2.0

    ``` sh
    rvm install ruby-2.0.0-p0
    rvm use --default ruby-2.0.0-p0
    ```

2. Update DAMS PAS and update gems:

    ``` sh
    cd /pub/damspas
    git checkout feature/rails4
    git pull
    bundle install
    ```

### If you're using Passenger, you will also need to update it:
1. Install Passenger:

    ``` sh
    gem install passenger
    passenger-install-apache2-module
    ```

2. Update Apache configuration with whatever the module installer outputs, something like:

    ```
    LoadModule passenger_module /path/to/rvm/gems/ruby-2.0.0-p0/gems/passenger-4.0.16/buildout/apache2/mod_passenger.so
    PassengerRoot /path/to/rvm/gems/ruby-2.0.0-p0/gems/passenger-4.0.16
    PassengerDefaultRuby /path/to/rvm/wrappers/ruby-2.0.0-p0/ruby
    ```

3. Restart Apache:

    ``` sh
    sudo apachectl restart
    ```