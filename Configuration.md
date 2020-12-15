You can access the interface via http://localhost:8181. The default username is admin and the default password is admin. You edit the config.yaml in dzgaboard/config folder to change the configuration.

### General Settings:
```yaml
general_settings:
  server:
    # This is the internal IP-address including port of the Dzgaboard server.
    dzgaboard_url: 0.0.0.0:8181
    # IP-address and port of Domoticz backend. Use 127.0.0.1 for local machine.
    domoticz_url: 127.0.0.1:8080
    # Username and password for Domoticz (if required)
    user: Username  
    password: Password
    # A random secret key used for Python authentication. Change to anything random.    
    secret_key: 6BaSYEI3ZcInlu31B4iUx  
  users:
    # Add users for Domoboard here. In this case login group "user" with username "username" and password "password"
    # or group "admin" with username "admin" and password "admin"
    username:
        group: user
        password: password  
    admin:
        group: admin
        password: admin
  domoboard:
    # True/False: show time in top bar
    time: 'True'
    # True/False: show date in top bar
    date: 'True'
    # Change this to display date/time in local language and format
    language: gb
    # Google Maps Embed API key
    google_maps_api_key: XXX
  # Required for plugin ANWB
  anwb:                                                                                                                                                                                                    
    startPoint: "address housenumber, city"                                                                                                                                                                                                               
    endPoint: "address housenumber, city"
  # Required for plugin iCloud                                                                                                                                                                                                        
  icloud:                                                                                                                                                                                                   
    user: apple-ID                                                                                                                                                                                                   
    password: ******                                                                  
```
