Drones are how we create, update, and remove data from Lair. Drones communicate over HTTP using a JSON API. Unlike Lair v1, Lair v2 does not communicate directly with MongoDB. 

If drones are adhering to the [drone specification](https://github.com/lair-framework/lair/wiki/Drone-Specification), they will authenticate using a `LAIR_API_SERVER` environment variable. This environment variable is setup like so, using your Lair username and password, NOT the database:
```
LAIR_API_SERVER='http(s)://username:password@host:port'
```
Example:
```
$ export LAIR_API_SERVER='https://admin@localhost:secretstuff@192.168.1.2:11013'
$ drone-nmap zsXkdFR98ZXnj7WqP file.xml
``` 

### SSL Certificate Errors
Drones by specification will validate certificates when connecting over SSL. If you are using a self-signed certificate you should use the `-k` option to disable this validation.

### Drone List
Drones are no longer distributed as a single Python package, instead many of them are now single compiled binaries, and are written in Go. For more information on writing drones, see the [drone specification](https://github.com/lair-framework/lair/wiki/Drone-Specification). Below is a list of drones that are ready for use:
- [drone-nmap](https://github.com/lair-framework/drone-nmap)
- [drone-nessus](https://github.com/lair-framework/drone-nessus)
- [drone-whois](https://github.com/lair-framework/drone-whois)
- [drone-shodan](https://github.com/lair-framework/drone-shodan)
- [drone-export](https://github.com/lair-framework/drone-export)
- [drone-raw](https://github.com/lair-framework/drone-raw)
- [drone-raw-v1](https://github.com/lair-framework/drone-raw-v1)
- [drone-cookiescan](https://github.com/lair-framework/drone-cookiescan)
- [drone-blacksheepwall](https://github.com/lair-framework/drone-blacksheepwall)
- [drone-downgrade2to1](https://github.com/lair-framework/drone-downgrade2to1)

