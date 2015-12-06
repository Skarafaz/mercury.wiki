## Usage

Mercury-SSH reads configuration data from standard [JSON](http://en.wikipedia.org/wiki/JSON) files saved on the device's external storage. Simply put your configuration files into the folder named *Mercury-SSH* on the device's external storage and you are ready to go.

## Writing a configuration file

Few lines of code are better than thousand words, so let's start with a sample configuration file:

```javascript
{
    "name" : "Server",
    "host" : "192.168.0.1",
    "port" : 22,
    "user" : "user",
    "password" : "12345678",
    "commands" : [ {
        "name" : "Restart apache",
        "sudo" : true,
        "cmd" : "service apache2 restart"
    }, {
        "name" : "Rsync",
        "sudo" : true,
        "cmd" : "rsync -a --delete /src/ /dst/"
    } ]
}
```

As you can see, a configuration file wrapps all the information you need to connect to a remote server and all the commands you want to send to it into a JSON object. The structure of this object is quite simple and is summarized below.

**Server property summary**

Property | Type | Notes
---------|------|-------
`name` | string | Friendly name (used as label). Optional, defaults to `"Server"`.
`host` | string | Target hostname or IP address. Mandatory.
`port` | integer | Target port (1-65535). Optional, defaults to 22.
`user` | string | Login user. Mandatory
`password` | string | Login password. Mandatory.
`commands` | array | An array of objects defining available commands for the server. Optional.

**Command property summary**

Property | Type | Notes | Description
---------|------|-------|------------
`name` | string | Friendly name (used as label). Optional, defaults to `"Command"`.
`sudo` | boolean | State if the command needs to be executed as root. Optional, defaults to `false`.
`cmd` | string | The command itself. Mandatory.

**Format**

Each configuration file must be an UTF-8/16/32 encoded text file with `.json` extension.