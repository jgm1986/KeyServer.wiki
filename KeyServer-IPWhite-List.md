# KeyServer IP White List

This field contains the IPs with authorization to use the KeyServer. Otherwise, the KeyServer sends to the client an error. You only can write one IP for each line inside white list file. This is an example of the White List file content:

```
127.0.0.1
192.168.11.2
```

**Note:** The whitelist is *optional*. If it's not present. All IP address can access to the KeyServer.



@TODO
  Examples of the entry specifications are:
	- 10.10.1.2 - All requests from IP 10.10.1.2
	- 10.10.0-255.0-255 - All requests from IPs within 10.10.0.0/16 subnet
**Info**: Multiples IPs, ranges and patterns can be stabilised separated with the `&` symbol. Example: `serverIpWhiteList=192.168.200.34 & 10.49.2.30` 