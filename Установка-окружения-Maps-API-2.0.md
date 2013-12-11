# Установка окружения на разных системах:

## Windows
1. Устанавливаем Nodejs с помощью [Nodejs Installer](http://nodejs.org/download/)
2. Для установки Grunt в коммандной строке выполняем
```bash
npm install -g grunt-cli
```
3. Устанавливаем PhantomJS с помощью [PhantomJS Installer](http://phantomjs.org/download.html)

Окружение готово к работе (:

## Mac OS X

1. Устанавливаем Nodejs с помощью [Nodejs Installer](http://nodejs.org/download/). Или с помощью homebrew:
```bash
brew install node
```
2. Для установки Grunt в коммандной строке выполняем
```bash
npm install -g grunt-cli
```
3. Устанавливаем PhantomJS с помощью [PhantomJS Installer](http://phantomjs.org/download.html). Или с помощью homebrew:
```bash
brew update && brew install phantomjs
```

## Ubuntu

1. Устанавливаем Nodejs:
```bash
sudo apt-get install python-software-properties
sudo add-apt-repository -y ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```
2. Для установки Grunt в коммандной строке выполняем
```bash
npm install -g grunt-cli
```
3. Устанавливаем PhantomJS:
```bash
cd /usr/local/share
sudo wget http://phantomjs.googlecode.com/files/phantomjs-1.8.1-linux-x86_64.tar.bz2
sudo tar xjf phantomjs-1.8.1-linux-x86_64.tar.bz2
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/local/share/phantomjs
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs
sudo ln -s /usr/local/share/phantomjs-1.8.1-linux-x86_64/bin/phantomjs /usr/bin/phantomjs
sudo apt-get install libfontconfig1
```