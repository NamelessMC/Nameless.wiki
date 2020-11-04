Install NamelessMC FAST by copying a couple commands to a terminal.

## Step 0: Make sure you're the root user
If not, run `sudo -i`

## Step 1: Install docker
First check if you already have docker installed! Run `docker --version`

Ubuntu/debian: `apt install docker.io`

Most other linux distributions:
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

## Step 2: Install docker-compose
Ubuntu/debian:
```
apt install docker-compose
```
Other linux distributions: https://docs.docker.com/compose/install/

## Step 3: Download docker-compose file
```
mkdir -p /opt/nameless && cd /opt/nameless
wget https://github.com/NamelessMC/Nameless-Docker/raw/master/docker-compose.yml
```

## Step 4: Start website
```
docker-compose up -d
```

## Step 5: Done
After waiting about a minute you should now see your nameless website running on port 80. During the installer, use the following database credentials:
* address: `db`
* port: `3306`
* username: `nameless`
* password: `nameless
* database name: `nameless`

The password is not secure but that's fine, the database is only accessible to the nameless website, it is not open to the internet.

## Further advanced setup

Your website files are in `/opt/nameless/web`, you can upload any custom templates there.

TODO: Instructions for HTTPS using a reverse proxy and phpmyadmin
