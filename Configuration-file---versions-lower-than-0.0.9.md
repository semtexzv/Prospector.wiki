Prospector does not use command-line flags for configuration. Instead, it uses one JSON file that contains 
all configuration information.

This file is automatically created in working directory of the miner if it doesn't yet exist. Default 
file name is `config.json`.

# File format 
Generated configuration file looks something like this: 
```
{
  "pools": {
    "eth": {
      "url": "stratum+tcp://daggerhashimoto.eu.nicehash.com:3353/",
      "username": "18FcsT6g5FtrFwXiWsxCZ1M3fbKfdG531W",
      "password": "x"
    },
    "xmr": {
      "url": "stratum+tcp://cryptonight.eu.nicehash.com:3355/",
      "username": "18FcsT6g5FtrFwXiWsxCZ1M3fbKfdG531W",
      "password": "x"
    },
    "sia": {
      "url": "stratum+tcp://sia.eu.nicehash.com:3360/",
      "username": "18FcsT6g5FtrFwXiWsxCZ1M3fbKfdG531W",
      "password": "x"
    }
  },
  "gpu-coin": "sia",
  "cpu-coin": "xmr",
  "gpus": {
    "(0:0)": {
      "enabled": true,
      "label": "GeForce GTX 1070"
    },
    "(0:1)": {
      "enabled": true,
      "label": "GeForce GTX 1070"
    }
  },
  "cpu": {
    "enabled": false,
    "label": "CPU"
  }
}
```

This file has several sections

- `pools` : Contains pool URL, username and password for each coin separately. Coins are identified by lowercase abbreviations like 'eth', 'btc', 'sia'.

- `gpu-coin`, 'cpu-coin' : is used to select, which coin the miner will start to mine upon launch.

- `gpus` : Contains configuration for each GPU, Currently, this configuration is only used to enable/disable individual gpus. Information about GPUS on the system can be retrieved by running `prospector list-devices -v`

- `cpu` : Is used to enable/disable CPU mining.

## Editing configuration file
Prior to starting miner, the user should make several changes to this file. 

1. Pool information: User should replace pool information, so miner will start mining under his username on his preferred pool.
2. Coins: User should change what coins miner will mine to his preference
3. Devices: User should disable devices that he does not want to mine on by changing `enabled` flag to `false`


### Multiple configurations
Miner can use configuration file in any location, by passing `-c <name>` or `--config <name>` to miner when starting. This makes it easy to run multiple configurations.