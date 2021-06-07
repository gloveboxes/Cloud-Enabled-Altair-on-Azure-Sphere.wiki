In this unit you will learn how to generate the MQTT client certificates for the test.mosquitto.org MQTT Broker.

Download the Mosquitto Certificate Authority certificate [mosquitto.org.crt (PEM format)](https://test.mosquitto.org/) and save in the HighLevelApp/Certs folder.

## Generate the client certificates with openssl

For Linux users, openssl is included. For Windows users either download ```openssl``` from [openssl.org](https://wiki.openssl.org/index.php/Binaries), or use [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Windows Subsystem for Linux).

1. Generate a Certificate Signing Request (CSR) using the openssl utility. Generate a private key:

    ```bash
    openssl genrsa -out client.key
    ```

2. Generate the CSR:

    ```bash
    openssl req -out client.csr -key client.key -new
    ```

3. Open the client.csr with your favorite text editor and copy and paste the CSR into the [Generate a TLS client certificate form](https://test.mosquitto.org/ssl/). After you submit the form, the *client.crt* certificate will be generated for you to download. The certificates are valid for 90 days.

4. Create a temporary folder named *mosquitto-certs* and copy the certs that you download or generate to this fold. 

4. There should be three files in the *mosquitto-certs* folder.

    mosquitto-certs/
      mosquitto.org.crt
      client.key
      client.crt
      