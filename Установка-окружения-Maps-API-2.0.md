**Способы установки окружения:**
# Установка Node.js
## Mac OS X
### Using package
[Simply download Macintosh Installer](http://nodejs.org/download/)

### Using homebrew
```bash
brew install node
```

## Ubuntu
### Using source code
```bash
sudo apt-get install python g++ curl libssl-dev make
wget http://nodejs.org/dist/v0.10.4/node-v0.10.4.tar.gz
tar -xzf node-v0.10.4.tar.gz
cd node-v0.10.4/
./configure
make
sudo make install
export PATH=/usr/local/bin/node:$PATH
```

### Using deb-package
```bash
sudo apt-get install python-software-properties
sudo add-apt-repository -y ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

***

# Установка Grunt
```bash
sudo npm install -g grunt-cli
```

***

# Установка PhantomJS

## Mac OS X
### Download from site
Simply [download](http://phantomjs.org/download.html) archive and extract (unzip) the content.
### Using homebrew
```bash
brew update && brew install phantomjs
```

## Ubuntu 12.04
```bash
cd /usr/local/share
sudo wget http://phantomjs.googlecode.com/files/phantomjs-1.8.1-linux-x86_64.tar.bz2
sudo tar xjf phantomjs-1.8.1-linux-x86_64.tar.bz2
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/local/share/phantomjs
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/bin/phantomjs
sudo apt-get install libfontconfig1
```