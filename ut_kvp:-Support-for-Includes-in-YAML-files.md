# UT_KVP Includes

The ut_kvp module now supports incorporating external YAML includes via local file references or URLs, providing greater flexibility in configuration management.

The feature offers flexible configuration by allowing you to seamlessly include both local YAML files and remote YAML files, fetched over the network, it requires no code modifications.

**Examples:**

* **Local File Inclusion:**
   ```yaml
   include: database_settings.yml
   ```
   This line would embed the contents of a file named `database_settings.yml`, located in the same directory as the main YAML file.

* **Remote File Inclusion:**
   ```yaml
   include: https://raw.githubusercontent.com/example/repo/main/common_settings.yml
   ```
   This line would download and incorporate the contents of the `common_settings.yml` file hosted on GitHub.

You can include as many files as needed(currently configured to 10), and these files can themselves include other files, forming a nested structure to organize your configuration effectively.  For instance, your main configuration could include a file for network settings, which then includes a file for specific WiFi configurations.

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


