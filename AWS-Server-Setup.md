# Server setup

## Server
* Create an EC2 micro server based on Ubuntu 18.04 LTS
* Set root volume to have 16 GB of space
* Create an elastic IP and assign to that instance
* Create a 4 GB swap file according to instructions here: https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04
```
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
* Add this to `/etc/fstab`: `/swapfile none swap sw 0 0`

### Add more space (until next rebuild of machine)

Follow instructions [here](https://medium.com/@dharanviper/how-to-attach-and-permanent-mount-an-ebs-volume-to-ec2-linux-instance-dec32deba9f2) to create a 10 GB volume and attach it to the instance.

## Setup accounts and directories

Create user for the application 
* `sudo adduser app --disabled-password`
* `sudo usermod -a -G www-data app`
* `sudo usermod -a -G www-data ubuntu`

* `sudo mkdir /var/www/sarp`
* `sudo mkdir /var/www/sarp/tiles`
* `sudo mkdir /var/www/sarp/site`
* `sudo chown -R app:www-data /var/www/sarp`


## Clone the repository
* `sudo su app`
* `cd ~`
* `git clone https://github.com/astutespruce/sarp-connectivity.git sarp`
* `cd sarp`
* create and populate the environment variables: `vim api/.env`:
```
SENTRY_DSN = <SENTRY_KEY>
```

* create and populate the environment variables: `vim ui/.env.production`:
```
GATSBY_MAPBOX_API_TOKEN = <token>
GATSBY_SENTRY_DSN = <dsn>
GATSBY_GOOGLE_ANALYTICS_ID = <ga id>
GATSBY_API_HOST = <root URL of API host>
GATSBY_TILE_HOST = <root URL of tile host>
```


## Install and build mbtileserver

* Install go 1.13 according to the installation instructions on the Golang site: https://github.com/golang/go/wiki/Ubuntu
* note: `go get` installs to ~/go` by default
* `sudo su app`
* `go get github.com/consbio/mbtileserver`, this installs `mbtileserver` to `~/go/bin/mbtileserver`

## Install `nodejs` 10:
* as `ubuntu` user
* `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
* `sudo apt-get update && sudo apt-get install -y nodejs`

## Install nginx
Basic instructions here: https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940
and here: https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04

* `sudo apt-get update && sudo apt-get install -y nginx`
* update firewall to allow nginx: `sudo ufw allow 'Nginx Full'`
* remove the default config file: `sudo rm /etc/nginx/sites-enabled/default`
* copy `/deploy/nginx.conf` in the repo directory and rename to `/etc/nginx/sites-available/sarp`: `sudo cp /home/app/sarp/deploy/nginx.conf /etc/nginx/sites-available/sarp`
* if this is a staging server, use `/deploy/nginx.conf.staging` instead: sudo cp /home/app/sarp/deploy/nginx.conf.staging /etc/nginx/sites-available/sarp
* `sudo ln -s /etc/nginx/sites-available/sarp /etc/nginx/sites-enabled/`
* `sudo systemctl restart nginx`

On production server, using the main `nginx.conf` config file, setup SSL support according to the instructions [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04):
* `sudo add-apt-repository ppa:certbot/certbot`
* `sudo apt install -y python-certbot-nginx`
* `sudo certbot --nginx -d connectivity.sarpdata.com -d www.connectivity.sarpdata.com`

Verify that auto-renewal works:
* `sudo certbot renew --dry-run`


## Install Python 3.7, pipenv, and python dependencies
* `sudo apt install -y software-properties-common`
* `sudo add-apt-repository ppa:deadsnakes/ppa`
* `sudo apt install -y python3.7 python3-pip`
* `sudo python3.7 -m pip install pip` (note: since Python3.7 is using it's own version of pip, you must call it this way)
* `sudo python3.7 -m pip install pipenv`

As `app` user:
* `cd ~/sarp`
* `pipenv --three` (should automatically try to use 3.7)
* `pipenv install` (may need to `pipenv install --skip-lock` if it breaks during regular install)
* `pip install -e .`    (installs local folder in develop mode, to make accessing modules across folders easier)
* `mkdir data && mkdir data/api`


To test that things are working (copy the data up first - below):
* verify that the application runs: `export FLASK_APP=api.server` and `pipenv run flask run`.  Using another terminal, `curl http://localhost:5000/api/v1/dams/query/State` to verify that the API responds.
* repeat for `gunicorn`: `pipenv run gunicorn api.server:app -b 0.0.0.0:8001`.

Note: it will raise warnings about Sentry not being configured, even if Senty info is setup in `.env` file above.  This is expected.  Senty is only used when starting up from production service below.


## Initial data and tiles
* copy up tiles and data per instructions below


## Setup services
As `ubuntu` user:
* `sudo cp /home/app/sarp/deploy/service/* /etc/systemd/system/`

Verify that each service runs properly.  For each service name in `deploy/service/<service_name>.service`
* `sudo service <service_name> start`
* `sudo service <service_name> status` (look for errors or success)
* `sudo service <service_name> stop`

Enable these on restart:
* `sudo systemctl enable flask`
* `sudo systemctl enable mbtileserver`

### Routine data transfer and code updates

## Copying tiles up
* on local (dev) machine, copy contents of `sarp/tiles` to server: `scp *.mbtiles sarp:/tmp`
* on remote machine (as `ubuntu` user): `sudo chown app:www-data /tmp/*.mbtiles`
* `sudo mv /tmp/*.mbtiles /var/www/sarp/tiles`
* restart `mbtileserver`: `sudo service mbtileserver restart`


## Copying data up
* on local (dev, copy `feather` files in `sarp/data/api/` to server: `scp *.feather sarp:/tmp`
* on remote: `sudo mv /tmp/*.feather /home/app/sarp/data/api`
* restart `flask`: `sudo service flask restart` then verify the API endpoints are up.

## Build and deploy frontend (needed after code updates)
* `sudo su app`
* `cd ~/sarp/ui`
* `npm install`  (note: if you have updated dependencies, you may need to remove `node_modules` folder and reinstall all. )
* `npm run deploy`

## Restart services after server restart

The services don't always restart cleanly after system restart, so also try to run them manually:
* `sudo service mbtileserver restart`
* `sudo service flask restart`
* `sudo service nginx restart`

After that, test the first few steps of the prioritization workflow here: https://connectivity.sarpdata.com/priority
1. Select state as unit
2. Select a state
3. If it shows the filters, everything is working as expected.  Otherwise, if it is not showing state boundaries for selection, there is a problem with `mbtileserver`.  If it is not showing filters, there is a problem with `flask`.  If you can't even boot the application, it is a problem with the `nginx` service or the underlying built JS.

