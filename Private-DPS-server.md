# How to create & setup a private dps server 

## API
You server must provide 2 services

### Server Time 

URL:{domain}/shared/servertime

Exemple: https://moongourd.com/shared/servertime

This service can return anything. The meter will just read the server time in the response header. So the content for the response doesn't matter

### DPS upload

URL: {domain}/{what you want here}

Example: https://moongourd.com/dpsmeter_data.php

The dps meter will send all the dps data to this URL. 

- Media type: "application/json"
- Encoding: UTF-8
- Method: POST

## DPS meter configuration
You can add one private server with the UI

![UI](http://img4.hostingpics.net/pics/18948720170324205213.png)

OR
 
You can edit window.xml config file, & add your server.
 
Example: 

```
  <teradps.io>
    <user></user>
    <token></token>
    <enabled>true</enabled>
    <private_servers enabled="true">
      <server>https://www.xxxxx.eu/shared/add_data</server>
    </private_servers>
  </teradps.io>
``` 


## Sample of uploaded data
TODO


## Annexe
The post request sended is raw. 

If you use php as server backend, you can use something like that to get the data: 
```$entityBody = file_get_contents('php://input');```

https://stackoverflow.com/questions/8945879/how-to-get-body-of-a-post-in-php/8945912#8945912