### Why and what is the motivation behind this?

Primary motto is focusing on tech@core and security in IoT solutioning, leveraging the powerful languages and open source projects build the efficient and powerful IoT solutions! In fact, these SDKs/libraries can be used in any backend development!
 
This is nothing to do with the actual development/manufacturing of IoT devices rather we focus more on IoT technology at core :)

​ONE and ONLY focus is technology@core. It will be the ​collection of SDKs and libraries useful for any kind of IoT backend projects.

This organization (Niha) is a collection of simple yet powerful Microservices useful for the IoT backend projects. To list a few very demanding needs from the various audiences
* Device to cloud communication
* Mobile to cloud communication
* Mobile to IoT device communication
* Push notifications - Cloud to mobile app consumer

### Microservices Components
> In progress

Components will fall under one of the categories
* Security
**OAuth
** ACL
* Mobile
** Android
** iOS
* Messaging
** MQTT
** AMQP
* Notification
** Push notification
* REST
* Functional
** Health
** Home
** Automobile
** Government
** Agriculture

|Name|Purpose|
|----|-------|
|niha-http-backend-rest-client|Reusable REST client backend components|
|niha-mqtt-spring|MQTT Spring library|
|niha-mqtt-android-sdk|Android MQTT sdk|
|niha-amqp-spring|AMQP Spring library|
|niha-amqp-android-sdk|Android AMQP sdk|
|niha-iot-rule-engine|IoT rule execution framework|
|niha-notification-sdk||
|niha-android-notification-sdk||
|niha-push-notification-sdk|Server side sdk, which is responsible for sending notifications|
|niha-thing-repo||
|niha-thing-repo-java-sdk||
|niha-auth-server||
|niha-oauth-sdk||
|niha-subscription||
|niha-device-dashboard||
|niha-user-dashboard||
|niha-data-snapshot-repo||
|niha-data-snapshot-repo-java-sdk||

##### Project Dev guidelines
* It could be Gradle
* CI/CD - Travis
* Junits
* Integrations
* Performance
* Wiki - documentations
 
##### Dev process
![High level keywords](https://github.com/niha-jay/niha-doc/blob/master/dev_process.png)
