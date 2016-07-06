Written by @SleepSpace9

Steps for 2 servers were these:
- after start it has generated a **server.properties** with a password (e.g. "7a57a5a743894a0e", you will need it later in genisys.yml in your pocketmine directory
- then I changed the server-port in Synapse **server.properties** to 19132 and the ports of my pocketmine servers to another one (e.g. 19133, 19134 ...)
- in **genisys.yml** of the pocketmine servers I ...
  - enabled synapse, 
  - added the password from Synapse server.properties, 
  - set ```is-main-server: true``` and ```description: "1"``` at the lobby server, 
  - set ```is-main-server: false``` and ```description: "2"``` at the other server
- put the **SynapseTransfer** plugin (https://github.com/iTXTech/SynapseTransfer) to the pocketmine servers plugin directory
- after server start the plugin created a **config.yml** where I set this contents:
```yaml
---
list:
  1: "1"
  2: "2"
...
```
*Note:* **"1"** *and* **"2"** *has to match the description in* **genisys.yml***!*

*Snippet of* **start.sh** *for Synapse:*
```bash
if [ "$POCKETMINE_FILE" == "" ]; then
        if [ -f ./PocketMine-iTX.phar ]; then
                POCKETMINE_FILE="./PocketMine-iTX.phar"
        elif [ -f ./Genisys*.phar ]; then
                POCKETMINE_FILE="./Genisys*.phar"
        elif [ -f ./PocketMine-MP.phar ]; then
                POCKETMINE_FILE="./PocketMine-MP.phar"
        elif [ -f ./src/pocketmine/PocketMine.php ]; then
                POCKETMINE_FILE="./src/pocketmine/PocketMine.php"
        elif [ -f ./src/synapse/Synapse.php ]; then
                POCKETMINE_FILE="./src/synapse/Synapse.php"
        elif [ -f ./Synapse_1.0dev.phar ]; then
                POCKETMINE_FILE="./Synapse_1.0dev.phar"
        else
                echo "[ERROR] Couldn't find a valid Genisys installation."
                exit 1
        fi
```

*Snippet of* **genisys.yml** *of* **Server 1***:*
```yaml
synapse:
 #If you want to use Synapse API or connect to a synapse server, enable this
 enabled: true
 server-ip: 127.0.0.1
 server-port: 10305
 #If this client is the lobby or the main server
 is-main-server: true
 server-password: 7a57a5a743894a0e
 #Description of this client is the identifier of this client
 description: "1"
 #Disable RakLib means that players can only join via Synapse
 disable-rak: false
```

*Snippet of* **genisys.yml** *of* **Server 2***:*
```yaml
synapse:
 #If you want to use Synapse API or connect to a synapse server, enable this
 enabled: true
 server-ip: 127.0.0.1
 server-port: 10305
 #If this client is the lobby or the main server
 is-main-server: false
 server-password: 7a57a5a743894a0e
 #Description of this client is the identifier of this client
 description: "2"
 #Disable RakLib means that players can only join via Synapse
 disable-rak: false
```

After this I started the Synapse Proxy, then the pocketmine servers, connected from MCPE to the Synapse server-ip and port and spawned in my lobby server.
I could do the command ```/listclients``` and also ```/transfer <player> 2```, but it lasted very long and the player tansfer did work for me only in-game and not from console.

Hopefully that's the way it should be configured, good luck! ;-)

- Performance on Linux is not as fast as on Windows, please wait for fix or Nemisys Project.