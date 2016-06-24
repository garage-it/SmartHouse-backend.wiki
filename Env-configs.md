If you need to set up environment variables - just copy ```.env.example``` to ```.env``` and feel free to set up

By default (without copying) will be work in ENV_CONFIG=development (all settings as in ```.env.example```)

The ```.env.example``` looks like
```sh
# ENV_CONFIG
# can be:
# development - set up on localhost:3000 with local mongo and local MQTT, uses by default
# heroku - set up to our heroku application
# cloud - For testing only. Set up to MQTT cloud test account
# test - It's config use for just for testing
ENV_CONFIG = development

# It's optional parameters, which can be used when NODE_ENV=heroku to set mongodb url and mqtt settings flexible
MONGO=<it's you cloud mongodb>
PORT='3000'
MQTT_PORT=<it's you mqtt port>
MQTT_HOST_NAME=<it's you mqtt host name>
MQTT_USER_NAME=<it's you mqtt user name>
MQTT_PASSWORD=<it's you mqtt password>
```