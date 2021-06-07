The cloud enabled Altair on Azure Sphere project connects to a Web Terminal over MQTT. By default the solution uses the publicly available **test.mosquitto.org** broker. The Altair on Azure Sphere MQTT client communicates with the broker over TLS using the wolfSSL library included with the Azure Sphere.

You need to generate the certificates the MQTT client will use to sign and encrypt the traffic between the Azure Sphere and the MQTT Broker. 

It is important to appreciate that even though the MQTT traffic is encrypted over the internet your data is publicly viewable on the *test.mosquitto.org* broker. You will learn later how to create and secure your own private Mosquitto MQTT Broker.

![](media/altair-web-terminal.png)

You will learn how to generate MQTT client certificates in the following exercise.