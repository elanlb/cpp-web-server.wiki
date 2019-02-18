## Requirements
- Ubuntu 18.04.2 or similar
- Internet connection

## Steps
Follow the steps in order and your installation should work.

### Add project
Clone repo
- `$ git clone https://github.com/elanlb/project-manager`

### Webserver setup
Install Apache
- `$ sudo apt update`
- `$ sudo apt install apache2`

Enable CGI
- `$ sudo a2enconf serve-cgi-bin`
- `$ sudo a2enmod cgid`

Set up directories
- `$ cd /etc/apache2`
- `$ sudo nano apache2.conf`
  - change `<Directory /var/www>` to `<Directory /home/elan/project-manager/web>`
- `$ sudo nano sites-available/000-default.conf`
  - change `DocumentRoot /var/www` to `DocumentRoot /home/elan/project-manager/web`
- `$ sudo nano conf-available/serve-cgi-bin.conf`
  - change `ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/` to `ScriptAlias /cgi-bin /home/elan/project-manager/cgi-bin`
  - change `<Directory "...` to `<Directory "/home/elan/project-manager/cgi-bin">`

Reload Apache
- `$ systemctl reload apache2` and enter password

### Database setup
Install database
- `$ sudo apt install postgresql-10`

Install libpqxx
- `$ ﻿﻿sudo apt install libpqxx-dev`

Set up database
- `$ sudo -u postgres createdb project-manager`
- `$ sudo -u postgres createuser cgi`
- `$ sudo -u postgres psql -d project-manager`
- `psql=# ALTER ROLE cgi WITH ENCRYPTED PASSWORD 'password';` (this should stay as password because that is what is used by the application)
- `psql=# \q`

Set up data
- `$ cd ~/project-manager/utilities`
- `$ sudo -u postgres psql -d project-manager -f setup.sql` (more information can be found on the [Database Structure](https://github.com/elanlb/project-manager/wiki/Database-Structure) page)

### Miscelaneous utilities
Install Crypto++
- `$ sudo apt install libcrypto++-dev`

Install spdlog
- `$ sudo apt install libspdlog-dev`