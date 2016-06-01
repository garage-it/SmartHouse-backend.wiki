```sh
# NODE_ENV
# can be:
# development - set up in development mode (localhost:3000) and connect with a local mqtt broker, uses by default
# cloud - set up in development mode (localhost:3000) and connect with a cloud mqtt broker
# heroku - set up to our heroku api application
NODE_ENV=development

# It's optional parameters, which can be used when NODE_ENV=heroku to set mongodb url and mqtt settings flexible

MONGO=<it's you cloud mongodb>
MQTT_PORT=<it's you mqtt port>
MQTT_HOST_NAME=<it's you mqtt host name>
MQTT_USER_NAME=<it's you mqtt user name>
MQTT_PASSWORD=<it's you mqtt password>
```