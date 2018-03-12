## Install xdebug:
* 'sudo apt install php-xdebug' on linux systems
* add xdebug settings on php.ini (on server or vagrant):

`[Xdebug]`

`xdebug.remote_enable=1`

`xdebug.remote_host=localhost`

`xdebug.remote_port=9000`

## Config PHPStorm:
* File > Settings
* Language & Frameworks > PHP:

`PHP language level: [PHP Version] 7.1`

`CLI Interpreter: Remote PHP 7`

* Language & Frameworks > PHP > Debug >> Xdebug:

`Debug port: 9000`

`Can accept external connections (enabled)`

## Create debug profile configuration:
* Run > Debug > Edit configurations
* Add new 'PHP Web Page':

`Server: [Create new server with your local vagrant parameters]`

`Start URL: [Insert url alias if exists, if not you can use the ip from the server]`
