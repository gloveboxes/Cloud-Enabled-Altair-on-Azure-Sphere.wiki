In this unit you will learn how to generate the MQTT client certificates for the test.mosquitto.org MQTT Broker.

## Mosquitto Certificates

This MQTT sample is going to connect to the [mosquitto.org](https://mosquitto.org) public test MQTT broker. You need to download and copy the ```mosquitto.org``` CA certificate and generated client certificates into the Azure Sphere application **AltairHL_emulator\certs** folder.

When you have completed the certificate step you should have **three** certificate files in the **AltairHL_emulator\certs** folder.

They will be named:

1. mosquitto.org.crt
2. client.key
3. client.crt

### Install openssl

For Linux users, you may need to install **openssl** if it is not installed by default. You can install openssl using your Linux distribution's package manager. For example, on Ubuntu ```sudo apt-get install openssl```.

For Windows users either download ```openssl``` from [openssl.org](https://wiki.openssl.org/index.php/Binaries), or use [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Windows Subsystem for Linux). Depending on the WSL Linux distribution you installed you may need to install **openssl**. You can install openssl using your Linux distribution's package manager. For example, on Ubuntu ```sudo apt-get install openssl```.

### Download the Mosquitto Certificate Authority certificate

Download the Mosquitto Certificate Authority certificate [mosquitto.org.crt (PEM format)](https://test.mosquitto.org/) and save it in the MQTT-C_Client\src\HighLevelApp\Certs folder.

### Generate the client certificates with openssl

1. Generate a Certificate Signing Request (CSR) using the openssl utility. Generate a private key:

    ```bash
    openssl genrsa -out client.key
    ```

2. Generate the CSR:

    ```bash
    openssl req -out client.csr -key client.key -new
    ```

3. Open the client.csr with your favorite text editor and copy and paste the CSR into the [Generate a TLS client certificate form](https://test.mosquitto.org/ssl/). After you submit the form, the certificate will be generated for you to download. The certificates are valid for 90 days.

4. Save the ```client.key``` and the downloaded ```client.crt``` into the MQTT-C_Client\src\HighLevelApp\Certs folder
