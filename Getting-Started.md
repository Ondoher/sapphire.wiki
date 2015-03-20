Getting Started
===============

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