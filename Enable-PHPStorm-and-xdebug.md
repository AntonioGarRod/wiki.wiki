## Install xdebug:
* 'sudo apt install php-xdebug' on linux systems
* add xdebug settings on php.ini (on server or vagrant):

`[Xdebug]`

`zend_extension="/usr/lib/php/20151012/xdebug.so"`

`xdebug.remote_enable=1`

`xdebug.remote_handler=dbgp`

`xdebug.max_nesting_level=4000`

`xdebug.remote_host=192.168.56.1`

`xdebug.remote_port=9000`

`xdebug.remote_log=/home/vagrant/logs/xdebug.log`

`xdebug.idekey=PHPSTORM`

`xdebug.profiler_enable = 0`

`xdebug.profiler_enable_trigger = 1`

`xdebug.profiler_output_dir = /home/vagrant/xdebug/profiler`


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
