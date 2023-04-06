
# Setup Instructions

### Pre-requisite
install postgresql #don't start it
install rabbitmq
install nvm # node 18
install python 3.9 # make it default python

```bash
brew update
brew install node yarn postgresql
brew install rabbitmq
brew install nvm
arch -arm64 brew install python@3.9

# install psql & rabbitmqctl in your path
export PATH=/opt/homebrew/bin/psql:/usr/local/opt/rabbitmq/sbin:$PATH
```


### Start Services
```bash
cd compose
docker-compose up --scale compose-db=1 -d # this will install postgres,mq,redis
```

### Install Packages & Load Data
Setup 3.9 python as default - before install node packages using pipfile in root folder
```bash
pipenv shell
cd packages/commonwealth
yarn install
yarn dump-db
yarn reset-db
yarn load-db
yarn migrate-db # optional if using latest dump
```

### Setup Environment Variables
In .env

```
NO_CLIENT=false #if you like to run local react app
```

### Start

```bash
yarn start #listen port 8080
```