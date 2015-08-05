The tile server used by the Explorer to render all the points is [Windshaft](https://github.com/CartoDB/Windshaft).

## Mapnik

On Ubuntu platform:
```bash
sudo add-apt-repository ppa:mapnik/v2.2.0
sudo apt-get update
sudo apt-get install libmapnik-dev
```

For other platforms, see Installation from Mapnik : https://github.com/mapnik/mapnik/wiki/Mapnik-Installation

## Node.js
Tested with node.js version 0.10

Windshaft relies on Node.js and since they are both under rapid development it is a good idea to use a version manager. We strongly advise use of [NVM](https://github.com/creationix/nvm) (Node Version Manager).
```bash
nvm install 0.10
```

NVM should automatically install the right NPM (Node Package Manager).


## Required tools
```
sudo apt-get install git build-essential
```

## Redis
Windshaft uses Redis to keep tiles styling
```bash
sudo apt-get install redis-server
```

## Tile Server
Required packages:
```bash
sudo apt-get install pkg-config libcairo2-dev libjpeg8-dev libgif-dev
```
1. Clone Canadensys [tile-server](https://github.com/Canadensys/tile-server).
1. Inside the 'tile-server' folder:
```bash
npm install windshaft
```
1. Edit the file `config.json` to access your database.
1. Start the application : 
```bash
node tile-server.js
```



