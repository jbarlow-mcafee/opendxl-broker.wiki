The "Generate Client Configuration" page is used to generate a client configuration bundle that contains the files necessary for an OpenDXL Client to connect to the OpenDXL Broker.

[[images/generateclientconfiguration.png]]
<a href="images/generateclientconfiguration.png"><img src="images/generateclientconfiguration.png" alt="" width="700px" height="530px"></a>

The only required field in the form is `Common Name` which is a human readable name that can be used to identify the certificate. 

In the screenshot above, a certificate is being generated for use with the [OpenDXL MaxMind Service](https://github.com/opendxl/opendxl-maxmind-service-python). A common name of "maxmindservice" was selected to identity this certificate. 

# Client Configuration Bundle

Once the `Generate` button is pressed, a client configuration bundle named `opendxlclientconfig.zip` will be generated and downloaded. The bundle contains the files necessary for an [OpenDXL Client](https://github.com/opendxl/opendxl-client-python) to connect to the OpenDXL Broker.

| File      | Description |
| ----------|-------------|
| dxlclient.config | Contains the information necessary for an OpenDXL Client to connect to the OpenDXL Broker. The information in this file includes the IP addresses/hosts and ports for the broker along with the locations of required PKI files. |
| client.key | The private key for the OpenDXL Client. |
| client.crt | The certificate for the OpenDXL Client. |
| ca-broker.crt | The bundle of certificate authorities (CAs) for the broker. This bundle is used by an OpenDXL client to determine the authenticity of the broker that is being connected to. |