# Tech stack

## [MQTT](http://mqtt.org/)

MQTT is a protocol that we're using for interacting with devices

> MQTT is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol. It was designed as an extremely lightweight publish/subscribe messaging transport. It is useful for connections with remote locations where a small code footprint is required and/or network bandwidth is at a premium.

[MQTT.js](https://github.com/mqttjs/MQTT.js) -- client for connecting and communicating with MQTT Broker

## [RxJS v5.x](https://github.com/ReactiveX/RxJS)

Used for composing all system events into a stream to be able to use it in **scripts** or **websocket** publications

## [socket.io](http://socket.io/)

Socket.io is used to provide real time data via websockets to the clients, data like events from the devices

## [mongodb](https://www.mongodb.org/)

Mongo is used for storing system preferences

## [Cube](https://square.github.io/cube/)

Cube is supposed to be used to store timestamped data, like event log
