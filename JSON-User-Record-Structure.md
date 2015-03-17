# User Record Structure

## One JSON fileblob
Note that within the enclosing blob, each _settings_ object below is indexed via user number (see also _docusers_ example file)

```
        var settings = {
            alias: "",
            info: [],
            doing: "",
            confined: true,
            debug: {
                flow_control: false,
                message_posting: false,
                message_scan: false,
                instant_messaging: false,
                navigation: false,
                file_io: false,
                misc: false
        }
```