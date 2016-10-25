Thumty comes with two prebuild loaders: filesystem loader and HTTP loader.

By default all loaders are disabled.
For enabling loader it must be configured inside `"loaders" : {}` configuration. 

# Filesystem loader

Filesystem loader is intended to be used for loading source images from local file system.
The filesystem loader configuration key is ```local``` in loaders configuration.
There are only two parameters for configuring filesystem loader:
- base_path - the base path, relative to which source images are searched
- expires_in - the time, after which source image presumed expired

```json
{
    "loaders": {
        "local": {
            "base_path": "/var/www/example.com/images",
            "expires_in": "24h"
        }
    }
}
```