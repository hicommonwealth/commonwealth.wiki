# Geo Replication

## Architecture
<img width="724" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/860ffc4d-7a5a-4a92-b763-4fb2d68ae338">

## Test Plan

### Performance - webtest from different regions
- read should be faster to non-us ge location
- write should stay same


### POST - write scenarios - regression
- useMaster: true needs to be added to fetch sql statement right after we create new object

### Notifications/Websockets
- websocket socket.io needs to tested

### Observability
- combine datadog metrics should be reported


## Setup

## One Time Setup

### Heroku 
#### Create new app in --region eu
```
APP_NAME="commonwealth-beta-eu"
heroku create $APP_NAME --region eu
```

#### Copy all env variables from production master app except DATABASE_URL & HEROKU_*

```
# Replace these values with your own
SOURCE_APP_NAME="commonwealth-beta"
APP_NAME="commonwealth-beta-eu"

# Fetch all environment variables from source app
env_vars=$(heroku config --app $SOURCE_APP_NAME)

# Loop through the environment variables
while IFS= read -r line; do
  # Check if the variable is not DATABASE_URL and does not start with HEROKU_
  if [[ ! "$line" =~ ^DATABASE_URL= ]] && [[ ! "$line" =~ ^HEROKU_ ]]; then
    # Extract variable name and value
    var_name=$(echo "$line" | cut -d= -f1)
    var_value=$(echo "$line" | cut -d= -f2-)
    
    # Set the environment variable in the destination app
    heroku config:set $var_name="$var_value" --app $APP_NAME
  fi
done <<< "$env_vars"
```

#### Add new database replica - follower db to follow master from master app
```
SOURCE_APP_NAME="commonwealth-beta"
APP_NAME="commonwealth-beta-eu"
MASTER_DB=$(heroku pg:info DATABASE_URL -a ${SOURCE_APP_NAME}| grep -i 'Add-on:' | awk '{print $2}')
heroku addons:create heroku-postgresql:standard-0 --follow $MASTER_DB -a $APP_NAME
```

#### ADD MASTER_DATABASE_URL & READ_DATABASE_URL env variable to new app
```
APP_NAME="commonwealth-beta-eu"
heroku config:set MASTER_DATABASE_URL=$(heroku config:get DATABASE_URL) --app $APP_NAME

# Follower DB create in step above - we need to wait for provisioning to finish
heroku config:set READ_DATABASE_URL= --app $APP_NAME
```

#### attach custom domain eu.commonwealth.im to new eu app

```
APP_NAME="commonwealth-beta-eu"
CUSTOM_DOMAIN=eu.affinity.fun
heroku domains:add $CUSTOM_DOMAIN --app $APP_NAME
```

#### attach custom domain to us.commonwealth.im from existing app
```
SOURCE_APP_NAME="commonwealth-beta"
CUSTOM_DOMAIN=us.affinity.fun
heroku domains:add $CUSTOM_DOMAIN --app $SOURCE_APP_NAME
```

#### detach domain commonwealth.im from existing app

```
SOURCE_APP_NAME="commonwealth-beta"
CUSTOM_DOMAIN=affinity.fun
heroku domains:remove $CUSTOM_DOMAIN --app $SOURCE_APP_NAME
```

## CDN
### Add cname entry for region specific app
<img width="1090" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/b9e9787f-d4cb-49cc-b6ba-f69aae7719b2">

### App geo-steering load balance for root domain
https://developers.cloudflare.com/load-balancing/understand-basics/traffic-steering/steering-policies/geo-steering/#geo-steering
- Add two origin - & select geographic region for them

## Release - each time on release
Push existing master to new app
```
git push heroku master
```

