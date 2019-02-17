## Requirements
- Ubuntu 18.04.2 or similar
- Internet connection

## Steps
Follow the steps in order and your installation should work.

### Add project
Clone repo
- `$ git clone https://github.com`

### Webserver setup
Install Apache
- `$ sudo apt-get update`
- `$ sudo apt-get install apache2`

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
  - change `ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/` to `ScriptAlias /cgi-bin/ /home/elan/project-manager/cgi-bin`

Reload Apache
- `$ systemctl reload apache2` and enter password

### Database setup
Install database
- `$ sudo apt-get install postgresql-10`

Set up accounts
- `$ sudo -u postgres createdb project-manager`
- `$ sudo -u postgres createuser [username]`
- `$ sudo -u postgres psql`
- `psql=# grant all privileges on database project-manager to [username];` (make sure you add the semicolon)
- `psql=# \q`