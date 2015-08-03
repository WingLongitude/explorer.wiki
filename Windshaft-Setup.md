The tile server used by the Explorer to render all the points is Windshaft.

## Mapnik

Installation from Mapnik : https://github.com/mapnik/mapnik/wiki/Mapnik-Installation

On Ubuntu platform:
```bash
sudo add-apt-repository ppa:mapnik/v2.2.0
sudo apt-get update
sudo apt-get install libmapnik-dev
```

## Node.js
Tested with node.js version 0.10.21.

Windshaft relies on Node.js and since they are both under rapid development it is a good idea to use a version manager. We strongly advise use of [NVM](https://github.com/creationix/nvm) (Node Version Manager).
```bash
nvm install 0.10.21
```

## NPM
NPM (Node Package Manager) is used to download and install node.js applications and dependencies.
```bash
sudo apt-get install npm
```

## Required tools
```
sudo apt-get install git build-essential
```

## Redis
Windshaft uses Redis to keep tiles styling
```bash
sudo apt-get install redis-server
```

## Windshaft
Required packages:
```bash
sudo apt-get install pkg-config libcairo2-dev libjpeg8-dev libgif-dev
```

From the folder you want to install node.js applications:
```bash
npm install redis
npm install underscore
npm install semver
npm install windshaft
```