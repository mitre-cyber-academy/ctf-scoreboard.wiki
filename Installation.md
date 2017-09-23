## General

+ Install ruby.
+ In your terminal run `gem install bundle`
+ Run `bundle install`
+ Install postgres to your system (and create a role with your system username)
+ Run `bundle exec rake db:create`
+ Run `bundle exec rake db:schema:load`
+ Run `bundle exec rake db:seed`
+ Run `bundle exec rails s`
+ Open the webpage shown in your terminal from the last command in your browser.
+ Login to the registration app `http://localhost:3000/admin` as email: `rbclark@mitre.org`, password: `changeme` and change the password.

## With RVM on ArchLinux

Install the old Ruby 2.3.5 with openssl support (see [stackoverflow](https://stackoverflow.com/questions/15511943/troubles-with-rvm-and-openssl/46378301#46378301) and [archlinux wiki](https://wiki.archlinux.org/index.php/RVM#RVM_uses_wrong_OpenSSL_version)):

```
$ rvm pkg install openssl
$ rvm install 2.3.5 --with-openssl-dir=$HOME/.rvm/usr
```

Install bundle:

```
$ gem install bundle
$ bundle install
```

Now install PostgreSQL (see [archlinux wiki](https://wiki.archlinux.org/index.php/PostgreSQL)):

```
$ sudo pacman -Syu
$ sudo pacman -S postgresql
$ sudo -u postgres -i
[postgres]$ initdb --locale $LANG -E UTF8 -D '/var/lib/postgres/data'
[postgres]$ logout
$ sudo systemctl start postgresql.service
$ sudo -u postgres -i
[postgres]$ createuser --interactive
[postgres]$ logout
```

Follow the installation:

```
$ bundle exec rake db:create
$ bundle exec rake db:schema:load
```

Currently you should have an error like this:

```
$ bundle exec rake db:schema:load
rake aborted!
ArgumentError: missing required option :name
```

See issue [116](https://github.com/mitre-cyber-academy/registration-app/issues/116) (currently unsolved).

Follow the installation:

```
$ bundle exec rake db:seed
$ bundle exec rails s
```

Open the webpage shown in your terminal from the last command in your browser.

Login to the registration app `http://localhost:3000/admin` as email: `rbclark@mitre.org`, password: `changeme` and change the password.