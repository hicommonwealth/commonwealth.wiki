# Geo Replication

## Architecture
![Architecture](https://github.com/hicommonwealth/commonwealth/assets/4791635/860ffc4d-7a5a-4a92-b763-4fb2d68ae338)

## Implementation

The implementation details can be found at the following GitHub URL: https://github.com/hicommonwealth/commonwealth/pull/4328

### Database Replication at the Platform Level
Heroku, as a platform, supports inter-application and inter-region replication. We have successfully provisioned a follower database using these features.

### Sequelize Configuration at the Application Level
The Sequelize Object-Relational Mapping (ORM) possesses primitive functions to facilitate a leader-follower scenario. This includes:
- Designating the master for write operations and the follower for read operations within the Sequelize configuration
- The `useMaster: true` function, which is beneficial when one needs to deliberately redirect read operations to the master. This is particularly useful when retrieving recently written data that may not yet be replicated.

### Geo Steering at the DNS/CDN Level
The root domain can be configured to enable load balancing, which then redirects to the nearest regional application based on the user's geographical location.

## Test Plan

### Performance - Webtest from different regions
- The read operation should be faster in non-US geographic locations.
- The write operation should remain the same.

### POST - Write Scenarios - Regression
- `useMaster: true` needs to be added to fetch SQL statements right after creating a new object.

### Register/Login Scenario(s) 
- wallets
- social media
- magic links

### Notifications/Websockets
- Websocket Socket.io needs to be tested.

### Observability
- Combine Datadog metrics should be reported.

### Failure Scenario(s)
- In instances where a local region application fails or is temporarily unavailable due to maintenance, the Content Delivery Network (CDN) or Domain Name System (DNS) load balancer should redirect the user to the master or another available region

### Add custom domain
- Clients request custom domain which we add on heroku app directly
- Need to test with new setup everything is working as expected for custom domains
- Document any new steps or guidance for client or support
- Steps to follow for custom domains - https://github.com/hicommonwealth/commonwealth/wiki/custom-domains

## Setup

### One Time Setup

#### Heroku
##### Create a new app in the EU region
```bash
APP_NAME="commonwealth-beta-eu"
heroku create $APP_NAME --region eu
```

##### Copy all environment variables from the production master app, excluding `DATABASE_URL` and `HEROKU_*`
```bash
# Replace these values with your own
SOURCE_APP_NAME="commonwealth-beta"
APP_NAME="commonwealth-beta-eu"

# Fetch all environment variables from the source app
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

##### Add a new database replica (follower DB) to follow the master from the master app
```bash
SOURCE_APP_NAME="commonwealth-beta"
APP_NAME="commonwealth-beta-eu"
MASTER_DB=$(heroku pg:info DATABASE_URL -a ${SOURCE_APP_NAME} | grep -i 'Add-on:' | awk '{print $2}')
heroku addons:create heroku-postgresql:standard-0 --follow $MASTER_DB -a $APP_NAME
```

##### Add MASTER_DATABASE_URL and READ_DATABASE_URL environment variables to the new app
```bash
APP_NAME="commonwealth-beta-eu"
heroku config:set MASTER_DATABASE_URL=$(heroku config:get DATABASE_URL) --app $APP_NAME

# Wait for the provisioning of the follower DB created in the previous step to finish
heroku config:set READ_DATABASE_URL= --app $APP_NAME
```

##### Attach the custom domain eu.commonwealth.im to the new EU app
```bash
APP_NAME="commonwealth-beta-eu"
CUSTOM_DOMAIN=eu.affinity.fun
heroku domains:add $CUSTOM_DOMAIN --app $APP_NAME
```

##### Attach the custom domain to us.commonwealth.im from the existing app
```bash
SOURCE_APP_NAME="commonwealth-beta"
CUSTOM_DOMAIN=us.affinity.fun
heroku domains:add $CUSTOM_DOMAIN --app $SOURCE_APP_NAME
```

##### Detach the domain commonwealth.im from the existing app
```bash
SOURCE_APP_NAME="commonwealth-beta"
CUSTOM_DOMAIN=affinity.fun
heroku domains:remove $CUSTOM_DOMAIN --app $SOURCE_APP_NAME
```

### CDN
#### Add CNAME entry for region-specific app
![CDN Architecture](https://github.com/hicommonwealth/commonwealth/assets/4791635/b9e9787f-d4cb-49cc-b6ba-f69aae7719b2)

#### App geo-steering load balancing for root domain
- Traffic Steering - [Geo Steering](https://developers.cloudflare.com/load-balancing/understand-basics/traffic-steering/steering-policies/geo-steering/#geo-steering)
- two origins should be added, and a specific geographic region should be selected for each. By specifying all server(s) across all geographic origins according to their preference order, automatic failover between regions can be effectively achieved.

## Release
Perform a regular release by pushing to both the master and regional apps:
```bash
git push heroku master
```

