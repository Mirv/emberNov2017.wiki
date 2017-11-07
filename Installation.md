
## Installation

1. Check node.js installed
1. Install emberjs CLI
1. Install yarn (instead of bower)
1. Tweak live reload for C9
1. Install watchman
1. PhantomJS 

---

* Yarn not bower - https://www.npmjs.com/package/yarn/tutorial
* [Old](https://community.c9.io/t/ember-2-cli-installing/13466)
* [Oldish install guide](https://ember-cli.com/user-guide/)
* Migrating to yarn from bower - because it breaks less - [Link](https://bower.io/blog/2017/how-to-migrate-away-from-bower/)
  * https://github.com/sheerun/bower-away
* Video walk thru of installing & tweaking live changes - [Link](https://thejsguy.com/2016/01/12/running-ember-cli-on-cloud-9-ide.html) - trouble shooting tips at end
* Karma / PhantonJS on cloud9 - [Link](http://karma-runner.github.io/0.13/plus/cloud9.html)
* Watch man install - [Link](https://codeyarns.com/2015/02/10/how-to-install-and-use-watchman/)
* Configure port for ember CLI - [Link](https://guides.emberjs.com/v2.16.0/configuring-ember/configuring-ember-cli/)

---
## Check node.js installed

> node -v

## Install ember CLI

> `npm install -g ember-cli`

## Install Yarn

> `npm install -g yarn`

## Configure C9 auto loading

config/enviroment.js (edit)

Two code configurations to be changed in separate files.

Drop this first chunk in then, tweak for every project it's dropped into ... the `APPNAME-USERNAME` needs to change in both places.

```
module.exports = function(environment) {
  ...
  
  ENV.contentSecurityPolicy = {
        'script-src':  "*",
        'font-src':    "*",
        'connect-src': "'self' wss://APPNAME-YOURUSERNAME.c9users.io:8081/",
        'style-src':   "'self' https://APPNAME-YOURUSERNAME.c9users.io:8081/",
        'object-src':  "*",
        'img-src':     "*"
    };
  ...
```
.ember-cli (edit)

```
 ...
  {
   ...
  "disableAnalytics": false,
  "live-reload-port": 8081,
  "port": 8080
}
```
## Watchman

`npm install watchman` // This fails to do it right

Run these from console of Cloud9 ...

```
git clone https://github.com/facebook/watchman.git
cd watchman
./autogen.sh
./configure
make
sudo make install
```
* Note if make fails w/`<include python.h>`- python might be downloaded, but isn't installed to path etc ...  `sudo apt-get install python-dev` to get it.


Your build configuration:
```
        CC = gcc
        CPPFLAGS =  -D_REENTRANT -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE 
        CFLAGS = -g -O2  -Wall -Wextra -Wdeclaration-after-statement -g -gdwarf-2 -fno-omit-frame-pointer
        CXX = g++ -std=c++11
        CXXFLAGS = -g -O2 -Wall -Wextra -g -gdwarf-2 -fno-omit-frame-pointer
        LDFLAGS = 
        prefix: /usr/local
        version: 4.9.0
        state directory: /usr/local/var/run/watchman
```
Default output too - /tmp/.watchman.yourusername.log

## Phantom JS

Automated Test running hook in (headless).

`npm install -g phantomjs-prebuilt`

> /home/ubuntu//.nvm/versions/node/v6.11.2/lib/node_modules/phantomjs-prebuilt/lib/phantom/bin/phantomjs

sudo apt-get update