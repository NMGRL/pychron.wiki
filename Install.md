Download the current installer script

[install.sh](../blob/release/py3/v18.2/app_utils/install.sh)

Download installer using wget or curl

```
$ wget https://raw.githubusercontent.com/NMGRL/pychron/release/py3/v18.2/app_utils/install.sh
```
or

```
$ curl -O https://raw.githubusercontent.com/NMGRL/pychron/release/py3/v18.2/app_utils/install.sh
```

run the script from the terminal
```
$ cd /path/to/install.sh
$ ./install.sh
```
The script will ask a few questions at the start. Then it will take a few minutes for this script to complete.

## Simple Initalization File

```
<?xml version='1.0' encoding='ASCII'?>
<root>
    <globals>
    <globals>
<plugins>
    <general>
      <plugin enabled='true'>ArArConstants</plugin>
      <plugin enabled='true'>DVC</plugin>
      <plugin enabled='true'>GitHub</plugin>
      <plugin enabled='true'>Pipeline</plugin>
      <plugin enabled='true'>Update</plugin>
    </general>
    <hardware>
    </hardware>
    <data>
    </data>
    <social>
      <plugin enabled='false'>Email</plugin>
      <plugin enabled='false'>Twitter</plugin>
    </social>
  </plugins>
</root>
```

## Startup tests
```
- plugin: ArArConstantsPlugin
  tests:
- plugin: DVC
  tests:
    - test_database
    - test_dvc_fetch_meta
- plugin: GitHub
  tests:
    - test_api
```