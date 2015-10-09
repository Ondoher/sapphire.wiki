## Installing Sapphire
We’re going to make a quick application to get up and running with Sapphire. Create a project directory to work in then execute the following commands at a command prompt within that directory.

```bash
npm install –g sapphire-express
npm install sapphire-express
npm install q
sapphire install
sapphire app test
test #windows
. test #osx or linux
node server
```

In your browser, hit the following url: [localhost:8080](http://localhost:8080). Wee, wasn’t that fun? Let’s look at these commands one at a time and see what we did.

```bash
npm install –g sapphire-express
```

This installs the sapphire-express framework globally. This will give access to the sapphire command line tool which we will use heavily when developing an application. This tool is used to create boilerplate for a number of sapphire features.

```bash
npm install sapphire-express
npm install q
```

These commands install sapphire and Q into your project node_modules directory.

```bash
sapphire install
```

This installs the server.js file that will be used to run sapphire applications. Although this file can be changed, it should not need to be.

```bash
sapphire app test
```

This creates a basic application named *test*. It also creates a batch file (for Windows) and a shell script (for OSX and Linux) that configures the system variables which point to the configuration for the application.

To call this, use one of these commands:

##### Windows
```bash
test
```

##### OSX or Linux
```bash
. test
```

```bash
node server
```

Now the server is running and can be reached at [localhost:8080](http://localhost:8080).

## Using the Command Line Tool
In the installation walk through above Sapphire was installed using the -g flag. When this flag is used, the command line interface of sapphire is installed. Use the CLI to create boilerplate for various features of the framework. 

The command line syntax is as follows
```
sapphire [install] | [app] <app> | [page|dialog|feature] <app> <name> | [vc] <app> <name> (<path>)
```

This first parameter is the command. The following commands are supported:

* ```install``` creates an installation of sapphire in the current directory. This will create the server.js file. 
* ```app``` creates a new application. This will create the basic file structure for the application. This application can be run immediately, although it is not very interesting. It also creates a batch or bash file to setup default values for ```node_env``` and ```node-config``` based on the current directory. 
* ```page``` creates a new page in the specified application.
* ```dialog``` creates a new dialog in the specified application
* ```window``` creates a new window in the specified application
* ```feature``` creates a new feature in the specified application
* ```vc``` creates a new empty view and controller, can specify the path to the assets folder

These features are explained [here](Architecture#terminology).

The following describe the various parameters used in these commands
* ```app``` the name of the application
* ```name``` the name of the page/dialog/feature/vc
* ```path``` used for vc to set the parent path of the assets folder. This is useful when using the site feature which is explained later.

## Configuration Files
There are a number of configuration parameters that can be used with Sapphire right out of the box. These are specified in configuration files, which are JavaScript files that export an object containing these parameters. When processed, these configuration parameters can be accessed in the global variable CONFIG.

Sapphire uses two environment variables to find the configuration files. 

* ```node_config``` this specifies the base directory where the config.js file can be found. When a new application is created using the sapphire CLI, a default config file will be created.
* ```node_env``` this specifies the name of an environment sapphire has been deployed on. Typical values would be ```dev```, ```qa``` or ```prod```. The value of this variable will be used to construct the name of a configuration file that can override default values in config.js. The override file must be named ```config.<env>.js```. This override is implemented in the default config.js file that is created when the application is created using the Sapphire CLI.

The following are the configuration variables that can be set.

* ```port``` This is the port the server will run on. The default is ```8080```.
* ```server``` This is the full domain name that Sapphire will use to recognize itself. The default is ```localhost```
* ```baseUrl``` This is the baseUrl for the server. This value will be passed to the client application within the application's namespace. The default value is ```'http://localhost:8080/'```
* ```basePath``` This is the file system directory for the Sapphire installation. The default value is ```process.cwd()```
* ```sessionStore``` This is the type of storage for session information. This must be one of ```memcacheStore```, ```redisStore``` or ```cookieStore```.
* ```sapphireEncryptKey``` This is the key that will be used to encrypt sessions that are stored in cookies. There is a default value, but it should always be overridden.
* ```sapphireEncryptCipher``` This specifies a symmetric key cipher that will be used to encrypt cookie sessions. This must be a value supported by crypto.js. The default value is ```'aes-256-cbc'```
* ```mcServer``` If a memcache session store is used for sessions, then this specifies the memcache server. The default is ```'localhost:11211'```
* ```mcOptions``` This value is passed to the `memcached` module when creating the memcache client. The default value is ```{}```
* ```defaultApp``` if set, this is the name of an application that will be used, if no application is given on the url request.
* ```useCompression``` If true, then all responses will be gzipped. Default is ```false```.
* ```builderCache```: If true, then all files that are read when building an application will be cached in memory. This should be set to false when developing an application so that files that may be changed are not cached.
* ```minify``` If true, then javascript and css files are combined and minified before being delivered to the client.
* ```https``` Sapphire also supports deployment as an https server. To do so, use this configuration key, which will be an object with these two fields:
 * ```key```
 * ```cert```

This is an example of using this field:
```js
	https: {
		key : fs.readFileSync('./apps/sparcade/sapphire-config/certs/dev/key.pem', {encoding: 'utf-8'}),
		cert : fs.readFileSync('./apps/sparcade/sapphire-config/certs/dev/certificate.pem', {encoding: 'utf-8'}),
	}

```

In addition to these configuration parameters, any other values that an application wants to use can be added to a configuration file. These variables will then follow the same env rules as the system variables and will be available in the global variable CONFIG

Here is an example config file:

```js
fs = require('fs');

module.exports = {
	useCompression: false,
	builderCache: false,
	minify : false,
	https: {
		key : fs.readFileSync('./apps/sparcade/sapphire-config/certs/dev/key.pem', {encoding: 'utf-8'}),
		cert : fs.readFileSync('./apps/sparcade/sapphire-config/certs/dev/certificate.pem', {encoding: 'utf-8'}),
	}
};

```