This page walks through the steps necessary to install the OpenDXL Broker using the Docker command line interface (CLI). 

## Create OpenDXL Directory Stucture

Prior to installing the OpenDXL Broker, create a directory structure to contain the broker's configuration and log files. 

It is highly recommended that a root "opendxl" directory exists. This root directory will be common across the OpenDXL Broker, applications, and clients. Within the root "opendxl" directory, create a "opendxl-broker" directory which will contain the configuration and log files for the broker. 

[ ![](images/kitematic-install-0.png) ](images/kitematic-install-0.png)

The structure should appear as follows:

```
opendxl\ 
    opendxl-broker\
```

> ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **NOTE:** If you are using [Docker Toolbox for Windows](https://www.docker.com/products/docker-toolbox), this structure must be created under the current user's directory within the Windows "Users" directory.
>
> For example: `C:\Users\myuser\opendxl\openxl-broker`

## Create Docker Container

The next step is to execute the Docker `run` command to create the OpenDXL Broker container.

The structure of the command line is as follows:

``
docker run -d --name <container-name> -p <host-console-port>:8443 -p <host-broker-port>:8883 -v <host-log-and-config-dir>:/dxlbroker-volume opendxl/opendxl-broker
``


[ ![](images/kitematic-install-1.png) ](images/kitematic-install-1.png)

Type "opendxl-broker" in the search field as shown above. If the search field is not currently being displayed, click the **`+ NEW`** button in the upper-left corner of the interface and then type in the search string.

Click the **`CREATE`** button for the `opendxl\opendxl-broker` Docker image as shown above. The Docker image will be downloaded and a local container will be created.



``
docker run -d --name opendxl-broker -p 8443:8443 -p 8883:8883  -v /c/Users/csmith5/opendxl/opendxl-broker:/dxlbroker-volume opendxl/opendxl-broker
``