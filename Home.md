## Usage[使用]

Mercury-SSH reads configuration data from standard [JSON](http://en.wikipedia.org/wiki/JSON) files saved on the device's external storage. Simply put your configuration files into the folder named *Mercury-SSH* on the device's external storage and you are ready to go.
[水星SSH读取JSON标准[ ]配置数据（http://en.wikipedia.org/wiki/json）文件保存在外部存储设备。简单地把你的配置文件到该文件夹命名为“水星SSH *在设备的外部存储和你准备去。]

## Writing a configuration file[编写配置文件]

Few lines of code are better than thousand words, so let's start with a sample configuration file[没有几行代码都比上千个字，所以让我们从一个示例配置文件开始]:

```javascript
{
    "name" : "Mediaserver",
    "host" : "192.168.0.150",
    "port" : 22,
    "user" : "an",
    "password" : "12345",
    "commands" : [ {
        "name" : "Restart plex",
        "sudo" : true,
        "cmd" : "service plexmediaserver restart"
    }, {
        "name" : "Shutdown",
        "sudo" : true,
        "cmd" : "shutdown -h now"
    }, {
        "name" : "Rsync music",
        "sudo" : true,
        "cmd" : "rsync -a --delete --exclude '.@__qini' --chown=root:root --chmod=D775,F664 /mnt/nas/music/ /var/data/music/"
    } ]
}
```

As you can see, a configuration file wrapps all the information you need to connect to a remote server and all the commands you want to send to it into a JSON object. The structure of this object is quite simple and is summarized below.[正如你可以看到，一个配置文件封装所有你需要的信息连接到远程服务器和所有的命令，你想把它变成一个JSON对象。这个对象的结构很简单，下面就总结了。]

**Server property summary[服务器属性汇总]**

Property | Type | Notes | Description
---------|------|-------|------------
`name` | string | optional, defaults to `"Server"` | Friendly name (used as label).
`host` | string | mandatory | Target hostname or IP address.
`port` | integer (1-65535) | optional, defaults to 22 | Target port.
`user` | string | mandatory | Login user.
`password` | string | mandatory | Login password.
`commands` | array | optional | An array of objects defining available commands for the server. Read more for details.

**Command property summary**

Property | Type | Notes | Description
---------|------|-------|------------
`name` | string | optional, defaults to `"Command"` | Friendly name (used as label).
`sudo` | boolean | optional, defaults to `false` | State if the command needs to be executed as root.
`cmd` | string | mandatory | The command itself.

**Format**

Each configuration file must be an UTF-8/16/32 encoded text file with `.json` extension.
[每个配置文件必须是UTF-8编码的文本文件/ 16 / 32与` JSON `延伸。]