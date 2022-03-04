## Pre-Reqs

Before building the JAR or running the docker container:

- Create a Telegram bot using the botfather.
  - Configure the bot to give it access to group chat messages. (group privacy disabled)

Proceed with either the [Docker](#run-the-app---docker) or [Jar](#run-the-app---java-jar) instructions.

## Run the App - Docker

- Setup the volume for saving the search state

```bash
# Docker volume name (docker volume ls)
DOCKER_VOL=lemme-know-bot

docker volume create ${DOCKER_VOL}

# Container path for the search state (matches the Dockerfile)
CONTAINER_SAVE_DIR=/usr/src/app/state
```

- Run the container

```bash
docker run \
--detach \
--name lemme-know-bot \
--env BOT_TOKEN="MY-TOKEN-HERE" \
--env LKB_SEARCHES=${CONTAINER_SAVE_DIR}/lemme-know-bot-searches.edn \
--volume ${DOCKER_VOL}:${CONTAINER_SAVE_DIR} \
wdhowe/lemme-know-bot
```

### Sample Service Files

Systemd service file example (/etc/systemd/system/lemme-know-bot.service)

```bash
[Unit]
Description=Lemme Know Bot
Requires=docker.service
After=docker.service
 
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/root/scripts/lemme-know-bot-start.sh
ExecStop=/root/scripts/lemme-know-bot-stop.sh
 
[Install]
WantedBy=multi-user.target
```

Start script

```bash
#!/bin/bash

docker start $(docker ps -a | grep lemme-know-bot | cut -d" " -f 1)
```

Stop script

```bash
#!/bin/bash

docker stop $(docker ps | grep lemme-know-bot | cut -d" " -f 1)
```

Follow the logs

```bash
docker logs --follow $(docker ps | grep lemme | cut -d" " -f 1)
```

## Pre-Reqs - Java Jar

Pre-reqs for building the Java Jar.

- Install leiningen.
- Clone this project.
- Build the jar

```bash
lein uberjar
```

## Run the App - Java Jar

- Make your bot token available in the environment
  - Other env vars should be exported at this step if you would like to change any default settings.
  - See [Configuration](#configuration) for details.

```bash
export BOT_TOKEN="MY-TOKEN-HERE"
```

- Start the service

```bash
java -jar lemme-know-bot-VERSION-standalone.jar
```

## Telegram Group Setup

Once the service is running from one of the above methods:

- Add your bot to a Telegram group chat.
- Start chatting with your bot in the Telegram group chat.
  - Send '/help' to get started.