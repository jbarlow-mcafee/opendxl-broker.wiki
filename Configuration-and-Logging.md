# Output

The following file structure will be created in the specified output directory when the OpenDXL Bootstrap application is executed with the `application-template`.

```
config\
    dxlbroker.conf
    console\
        dxlclient.config
        dxlclient.config.tmpl
        dxlconsole.config
       logging.config
keystore\
    broker.crt
    broker.key
    ca-broker.crt
    ca-broker.key
    ca-client.crt
    ca-client.key
logs\
    console.log
    dxlbroker.log
policy\
```

Each of the files and directories listed above are described in detail below.

| Directory | Name | Description |
| ----------|------|-------------|
| config\\ | | This directory and its sub-directories contain all of the configuration files for the OpenDXL Broker and its associated management console. |
| | clean.py | The `clean.py` script cleans the application directory and file structure. This will result in any changes to the configuration and sample configuration files being reverted to the values in the associated "default" configuration files (see `\<app_name>\_config\` directory below). Also, any extra files found in the configuration and sample configuration directories will be removed. See the [Clean Script](#clean-script-cleanpy) section for detailed information regarding this script. |
| | dist.py | The `dist.py` script creates redistributable packages for the application. The first step this script performs is invoking the `clean.py` script (see [Clean Script](#clean-script-cleanpy)). See the [Distribution Script](#distribution-script-distpy) section for detailed information regarding this script. |
| | Dockerfile | [Dockerfile](https://docs.docker.com/engine/reference/builder/) that builds an image containing the application. The contents of this file also includes instructions for passing application configuration information to a container based on the image. See the [Docker Support](#docker-support) section for detailed information regarding this file. |
| | LICENSE | License information for the application. _This file should be updated to include license information related to the application_. |
| | MANIFEST.in | This file is used to generate the `MANIFEST` file that contains the list of files that will be included in the Python application package. By default the manifest includes the `LICENSE` file. |
| | README | README information that is included with the Python application package. _This file should be updated to include application-specific information_. |
| | README.md | README information that is typically used to describe a repository that contains the application source code such as [GitHub](https://github.com). _This file should be updated to include application-specific information_. |
| | setup.py | The setup script that is primarily used for building, distributing, and installing the application. |
| \\<app_name\>\\ |  | This directory is the application package that contains the generated application modules. |
|  | \_\_init\_\_.py  | Initialization module for the application package. |
|  | \_\_main\_\_.py  | This module is the "main" entry point for the generated application. When the application is executed, the code in this file is responsible for configuring logging, parsing the command line arguments, and launching the application.  |
|  | _version.py  | This file contains the version number for the application. The `__version__` value should be updated to reflect the current version of the application.  |
|  | app.py | The `application` module that contains the generated main application class.  The application class contains several callbacks that will be invoked during the application lifecycle (`on_load_configuration`, `on_register_event_handlers`, `on_register_services`, etc.). The main application class derives the `Application` base class which is a part of the OpenDXL Bootstrap library. For complete information regarding the `Application` base class see [this page](https://opendxl.github.io/opendxl-bootstrap-python/pydoc/baseapplication.html).|
|  | eventhandlers.py | The `eventhandlers` module contains the generated event handler callback classes. A unique callback class will be generated for each of the event handlers defined via the `eventHandlers` property of the `application-template` configuration file. By default, each event handler will log the event messages that are received. |
|  | requesthandlers.py | The `requesthandlers` module contains the generated request handler callback classes. A unique callback class will be generated for each of the request handlers defined via the `requestHandlers` property  for each service defined in the `application-template` configuration file. |
| \\<app_name\>\\_config\\ | | This directory (and its sub-directories) contain the "default" configuration files for the application and its related samples. |
| | \_\_init\_\_.py | Initialization module for the configuration package. |
| \\<app_name\>\\_config\\app\\ | | This directory contain the "default" configuration files for the application. |
| | \_\_init\_\_.py | Initialization module for the application configuration package. |
| | \<app_name\>.config | Configuration file that contains settings specific to the application. _This file should be updated to include settings that allow users to configure the application_. This is the application configuration file that will be included in the redistributable packages generated via the [distribution script](#distribution-script-distpy). |
| | dxlclient.config | Configuration file that contains settings for configuring the DXL client to connect to the DXL fabric. This is the DXL client configuration file that will be included in the redistributable packages generated via the [distribution script](#distribution-script-distpy). |
| | logging.config | Configuration file that contains logging settings for the application. This is the logging configuration file that will be included in the redistributable packages generated via the [distribution script](#distribution-script-distpy). |
| \\<app_name\>\\_config\\sample\\ | | This directory contains the "default" configuration files for the samples. |
| | \_\_init\_\_.py | Initialization module for the sample configuration package. |
| | dxlclient.config | Configuration file that contains settings for configuring the DXL client to connect to the DXL fabric in the samples. This is the DXL client configuration file for the samples that will be included in the application distribution file (`<app_name>-python-dist-<version>.zip`) generated via the [distribution script](#distribution-script-distpy). | 
| \\config\\ | | The directory containing the configuration files for the application. |
| | \<app_name\>.config | "Working" version of the application configuration file. This file may be edited to allow for in-place testing of the application (see use in [Tutorial](Tutorial-Part-1%3A-Overview)). However, running the [clean](#clean-script-cleanpy) or [distribution](#distribution-script-distpy) scripts will revert the values in this file to those contained in the  "default" configuration file  (see `\<app_name>\_config\app\<app_name>.config` file above). |
| | dxlclient.config | "Working" version of the DXL client configuration file. This file may be edited to allow for in-place testing of the application (see use in [Tutorial](Tutorial-Part-1%3A-Overview)). However, running the [clean](#clean-script-cleanpy) or [distribution](#distribution-script-distpy) scripts will revert the values in this file to those contained in the "default" configuration file (see `\<app_name>\_config\app\ dxlclient.config` file above). |
| | logging.config | "Working" version of the logging configuration file. This file may be edited to allow for in-place testing of the application. However, running the [clean](#clean-script-cleanpy) or [distribution](#distribution-script-distpy) scripts will revert the values in this file to those contained in the "default" configuration file (see `\app_name>\_config\app\ logging.config` file above). |
| \\doc\\ | | The root documentation directory containing the source files for end-user application documentation. The documentation source files are written using [reStructuredText](http://www.sphinx-doc.org/en/stable/rest.html) and converted to final documentation using the [Sphinx documentation generator](http://www.sphinx-doc.org/en/stable/). 
| | conf.py |The Sphinx build configuration file (contains configuration needed to customize Sphinx input and output behavior). |
| \\doc\\sdk\\ | | Directory containing source files for end-user application documentation. |
| | README.html | HTML-based `README` file that will be copied to the root of the application distribution file (`<app_name>-python-dist-<version>.zip`) when the [distribution script](#distribution-script-distpy) is executed. |
| | index.rst | The root (or main) documentation file written in [reStructuredText](http://www.sphinx-doc.org/en/stable/rest.html). This file should provide links to the other documentation files. |
| | ... | Several other documentation files are provided in the generated application including an overview of the application, installation and usage instructions, instructions for running samples, etc. All of these files are written in [reStructuredText](http://www.sphinx-doc.org/en/stable/rest.html). |
| \\sample\\ | | This directory contains the samples for the application. These samples will be included in the  application distribution file (`<app_name>-python-dist-<version>.zip`) when the [distribution script](#distribution-script-distpy) is executed.  |
| | common.py | The `common` module that is shared between the samples for the application. This module contains code to initialize logging and the location of the DXL client configuration to use in the samples.  |
| | dxlclient.config | "Working" version of the DXL client configuration file for the samples. This file may be edited to allow for in-place testing of the application samples (see use in [Tutorial](Tutorial-Part-1%3A-Overview)).  However, running the [clean](#clean-script-cleanpy) or [distribution](#distribution-script-distpy) scripts will revert the values in this file to those contained in the "default" configuration file (see `\<app_name>\_config\sample\ dxlclient.config` file above). |
| \\sample\\basic\\ | | Directory containing "basic" samples for the application. |
| | basic_sample.py | The "basic" sample that is generated for the application. By default, this sample will send an event that will be received by each event handler defined via the `eventHandlers` property of the `application-template` configuration file. The sample will also invoke (via synchronous request) each request handler defined via the `requestHandlers` property  for each service defined in the `application-template` configuration file. The response received for each of the requests will be displayed. |