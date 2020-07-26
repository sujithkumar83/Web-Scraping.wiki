# First time installation
* Sign into Docker Desktop
* Go to Settings--> Resources--> Network--Make DNS config manual (8.8.8.8). Then restart
* Open Command Prompt. 
** Type in `docker pull scrapinghub/splash`
** To run splash, `docker run -it -p 8050:8050 scrapinghub/splash`
* Open new tab on chrome and go to `localhost:8050`

# Repeat usage
* Right click on the docker desktop icon. Click Dashboard.
* You should see Splash under one of the names. Start directly from here

# For Windows home users. 
* Open Turn windows features on or off. Then uncheck  hyper v

# Install Docker Toolbox (Don't fr Enterprise Windows)
* Link for downloading the Docker toolbox [Docker Toolbox](https://github.com/docker/toolbox/releases)

# Installing Splash
* Open command prompt
* type in `docker pull scrapinghub/splash`
* Type in `docker run -it -p 8050:4050 scrapinghub/splash`

# Basic Docker commands
* For internal ip of the docker container `docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" f2f794021087`
* For Docker IP search for `Added by Docker Desktop' in C:\Windows\System32\drivers\etc\hosts` file
* For listing all the containers `docker container --ls all`
* For listing all active containers `docker container --ls`
* Other commands below

![Fig 1: Docker Container Commands](https://github.com/sujithkumar83/Web-Scraping/blob/master/imgs/Docker%20Commands.png)

# Resources
* Instructions and Guildelines- CONFIGURATION SECTION [Scrapy-Splash Github](https://github.com/scrapy-plugins/scrapy-splash)


