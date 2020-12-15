You can access the interface via http://localhost:8181. The default username is admin and the default password is admin. You edit the config.yaml in dzgaboard/config folder to change the configuration. See the example.yaml in dzgaboard/config folder.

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
### Navbar
```yaml
# Add Navbar items here. The key is the navbar link name. The first value is the URI name, second value can be any font awesome logo to be displayed.
navbar:
  menu:
    Menu-item:
      - section
      - icon_name
```
### Sections
```yaml
# Each navbar item needs a section. Components specify which components are displayed on the page.
# Other subsections contain names, Domoticz IDX's and options of the components displayed. Note: number must have quotes e.g: '123'
Section-name:
  # Reference the type of components to use. Component can be repeated with seperate [titles]. Needs to be one from the list of display components of plugins.
  display_components:
  - switches
  - camera[Frontdoor]
  - camera[Backdoor]
  - weather
  - news
  - map
  - domoticz_temp_charts
  - domoticz_smart_charts
  - domoticz_counter_charts
  - domoticz_percentage_charts
  - line_charts
  - area_charts
  - bar_charts
  - donut_charts
  - power_usage
  - serverlog
  - settings
 top_tiles:
   device_name:
     - '{idx}'
     - icon_name
 component1:
   device_name:
      -'{idx}'
      - {option 1}
      - {option 2}
 component2:
    display_name:
      - {option 1}
      - {option 2}
  camera:
    Frontdoor:
      url: http://x.x.x.x:88/cgi-bin/CGIStream.cgi?cmd=GetMJStream&usr=xxx&pwd=xxx
    Backdoor:
      url: rtsp://x.x.x.x:88/cgi-bin/CGIStream.cgi?cmd=GetMJStream&usr=xxx&pwd=xxx
```
