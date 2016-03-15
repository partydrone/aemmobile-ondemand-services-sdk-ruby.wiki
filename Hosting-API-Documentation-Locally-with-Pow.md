Although Pow is a Ruby app server, you can use it as a standard webserver to host static files.

## Download and Installation

You will need to download the API from Adobe to, and install the Pow server on, your local machine.

- [Adobe Experience Manager Mobile On-Demand Services API kit][api_link]
- [Pow server][pow_link]

[api_link]: https://helpx.adobe.com/digital-publishing-solution/help/integrating-dps.html#downloads
[pow_link]: http://pow.cx

## Configuration

1. The API ZIP file contains several other ZIP files—one of which is the API documentation. Unzip the API ZIP file.

2. Unzip the API documentation and rename the folder to `public`.

3. Create a symlink to the documentation in `~/.pow`. For example:

    ```
    $ ln -s ~/Developer/20160222-Adobe\ Experience\ Manager\ Mobile\ Content\ Producer\ Service\ API/public docs.aemmobile
    ```

4. Open `service.json` in the documentation directory and change the value of `basePath` to reflect your symlink:

    ```json
        "contact": "wwds@adobe.com"
      },
      "basePath": "http://docs.aemmobile.dev"
    }
    ```

5. Go to http://docs.aemmobile.dev in a browser!
