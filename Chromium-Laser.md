# Setup
1. Copy the snippet below (Everything between the `...`'s but not including them) to your `setupfiles/initialization.xml` file in the `<hardware>` section
2. Make sure Chromium has LAN checked in Remote Control 

⚠️ _I know this is cryptic. I don't have direct access to Chromium. Whoever does it would be great to get a screenshot and the correct terms_

3. Enter the ip address/network name for the Chromium computer in `initialization.xml` 

```xml
<host>192.168.40.39</host>
```

## `setupfiles/initialization.xml`

```xml
<hardware>
...

<plugin enabled="true">ChromiumCO2
  <manager enabled="true">stage_manager</manager>
  <klass>ChromiumCO2Manager</klass>
  <communications>
    <host>192.168.40.39</host>
    <port>1234</port>
    <kind>TCP</kind>
    <use_end>True</use_end>
  </communications>
  <mode>client</mode>
</plugin> 

...
</hardware>
```


## `setupfiles/startup_tests.yml`

```yaml
- plugin: ChromiumCO2
  tests:
     - test_communication
```


##  `setupfiles/chromium/stage.cfg`

```cfg
[General
[Axes Limits]
x=0,50
y=0,50
z=0,50
[Signs]
x=1
y=1
z=1
```