# UT_KVP Includes

The ut_kvp module now supports incorporating external YAML includes via local file references or URLs, providing greater flexibility in configuration management.

The feature offers flexible configuration by allowing you to seamlessly include both local YAML files and remote YAML files, fetched over the network, it requires no code modifications.

**Examples:**

* **Local File Inclusion:**
   ```yaml
   include: database_settings.yml
   ```
   This line would embed the contents of a file named `database_settings.yml`, located in the same directory as the main YAML file.

   ```yaml
   include_0: assets/include/4s.yaml
   ```
   This line would embed the contents of a file named `4s.yaml`, located in the directory: assets/include as the main YAML file.

   ```yaml
   !include assets/include/2s.yaml
   ```
   This line would embed the contents of a file named `2s.yaml`, located in the directory: assets/include as the main YAML file.


* **Remote File Inclusion:**
   ```yaml
   include: https://raw.githubusercontent.com/example/repo/main/common_settings.yml
   ```
   This line would download and incorporate the contents of the `common_settings.yml` file hosted on GitHub.

   ```yaml
   include_1: https://raw.githubusercontent.com/rdkcentral/ut-control/main/tests/src/assets/include/5s.yaml
   ```
   This line would download and incorporate the contents of the `5s.yaml` file hosted on GitHub.

   ```yaml
   !include https://raw.githubusercontent.com/rdkcentral/ut-control/main/tests/src/assets/include/5s.yaml
   ```
   This line would download and incorporate the contents of the `5s.yaml` file hosted on GitHub.


## Different types of support for includes

ut_kvp supports including external YAML content into a YAML document. This feature enables reusability and modularization of YAML configurations. Both mapping-based includes and tag-based includes are supported.


### 1. Mapping Style include:

External YAML files can be referenced inside mappings or lists using the include: key.

Example – sequence-include.yaml:

```yaml
---
"1":
  value: true
plugin:
  - include: assets/include/2s.yaml
  - include: https://raw.githubusercontent.com/rdkcentral/ut-control/main/tests/src/assets/include/3s.yaml
include_0: assets/include/4s.yaml
include_1: https://raw.githubusercontent.com/rdkcentral/ut-control/main/tests/src/assets/include/5s.yaml
```

Generated Output:

```yaml
"1":
  value: true
plugin:
- "2":
    value: true
- "3":
    value: true
"4":
  value: true
"5":
  value: true
```


### 2. YAML Tag !include

The YAML tag !include inlines the contents of an external file at the exact position of the tag.

Example – yaml_tags.yaml:

```yaml
---
"1":
  value: true
plugin:
  - !include assets/include/2s.yaml
  - !include assets/include/3s.yaml
"10": !include assets/include/4s.yaml
"11": !include assets/include/5s.yaml
```

Generated Output:

```yaml
"1":
  value: true
plugin:
- "2":
    value: true
- "3":
    value: true
"10":
  "4":
    value: true
"11":
  "5":
    value: true
```


### 3. Using !include Inside Sequences

The !include tag can also be used inside lists to compose arrays of included values.

Example – yaml_tags_in_sequence.yaml:

```yaml
# A single scalar value included from an external source
configItem:
  value: !include assets/include/2s.yaml

# A list of values, each included from a separate external source
listConfig:
  valueList:
    - !include assets/include/3s.yaml
    - !include assets/include/4s.yaml
```

Generated Output:

```yaml
configItem:
  value:
    "2":
      value: true
listConfig:
  valueList:
  - "3":
      value: true
  - "4":
      value: true
```

### 4. Sample Include Files

The above driver YAMLs rely on simple include files, each defining a single key:
* assets/include/2s.yaml
```yaml
---
"2":
  value: true
```

* assets/include/3s.yaml
```yaml
---
"3":
  value: true
```

* assets/include/4s.yaml
```yaml
---
"4":
  value: true
```

* assets/include/5s.yaml
```yaml
---
"5":
  value: true
```


Note : Use mapping-based include: when merging content broadly, and tag-based !include when you need precise placement inside mappings or lists.


You can include as many files as needed, and these files can themselves include other files, forming a nested structure to organize your configuration effectively.  For instance, your main configuration could include a file for network settings, which then includes a file for specific WiFi configurations.

## Example

1. **Main YAML File (`main.yml`)**

```yaml
hdmicec:
  extendedfeatures: false

include: hdmi_settings.yml
include: https://example.com/audio_settings.yml
```

* This file contains your primary configuration.
* Use `include <relative_path.yml>` for local files.
* Use `include <https://URL>` for remote files.

2. **Included YAML Files**

* **`hdmi_settings.yml`** (Local):

```yaml
myFeatures:
  enabled: true
```

* **`audio_settings.yml`** (Remote): 

```yaml
audio_settings:
  dolby_supported: true
```

3. **Accessing the data via kvp**

```c
BOOL dolbySupported;
BOOL myFeaturesEnabled;
dolby_supported = ut_kvp_getUInt32Field( gpMainTestInstance, "audio_settings.dolby_supported" );
...
myFeaturesEnabled = ut_kvp_getUInt32Field( gpMainTestInstance, "myFeatures.enabled" );

```

For more detailed information on the kvp module see [ut_kvp: A Flexible Key-Value Pair Framework](https://github.com/rdkcentral/ut-control/wiki/ut_kvp:-A-Flexible-Key%E2%80%90Value-Pair-Framework)

More Examples: https://github.com/rdkcentral/ut-control/tree/develop/tests/src/assets/include


