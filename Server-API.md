## Introduction
Configuration files

## Routing
The Sapphire server does things other than just routing control to your application. It also serves static files, routes services, and manages cookies and sessions.

---

### Application Routing
Applications can have sub-applications, for example, the application horizon could have two sub-applications, manage and operate, accessed through the urls “/horizon/manage” and “horizon/operate”. All applications live under the apps directory in the Sapphire root directory. “apps/horizon/operate/operate.js” would be the entry point for the “horizon/operate” application. All application files export a single function called `buildApplication` which takes three parameters, the request, the response and a callback. The callback should be invoked with the HTML to send to the browser. This is usually built using the Application call documented later in this chapter.

Before the `buildApplication` function is called, the request object is loaded with a session object and a cookies object. Any changes to the session object will be saved when the application is finished. This is also true of the cookies object. Cookies can be added to the cookies object under the request object, but should be added to the cookies object in the response object.

### Static File Routing
There are four types of static files:

* **Global static files**. These are the files available to all applications. They are in the /public/assets directory off the sapphire root.
* **Local static files**. These are files specific to an application or feature. They are located under the assets folder for the feature or application.
* **Page files**. These are the page template files; they will be served from pages directory under the application or feature directory.

* **Dialog files**. These are the dialog template files; they will be served from the dialogs directory under the application or feature directory.

---

### Service Routing
Service URLs take the following form:
```
<app>/services/<service>/[...objects]/<method>
```

| Parts |     |
| ---- | --- |
| *app* | The name of the application that implemented the service |
| *service* | The name of the service being called |
| *objects* | A nested list of objects, for example, *building/resources* |
| *method* | The specific service method being called |

**Example**: `/horizon/services/system/health`

To find the service code, the service router looks for a directory named services in the application directory, and within that directory tries to load `<service>.js`. Each service must export a function or object that corresponds to the first part of the service path. The router will then attempt to drill down into this service object to find the objects specified. For instance, if your service was named *account*, and you had an object named *settings* and a method named *set*, it would look for the presence of *settings* within the service object. The last part of the route is assumed to be the method name. The router will verify that this is a function, and then call it, passing the request, the response and the post data.

## Application Class
Use the Application class to specify all of the pieces of your application and assemble them into the HTML that will be delivered to the browser. The overall structure of the HTML document is defined in a file named `master.html`. This file is a simple outline of the document with placeholders for where various parts of the application will be located. This is the entire file.

```html
<html>
	<head>
		{favicon}
		{title}
		{metadata}
		{masterCSS}
	</head>
	<body class="{states}">
		{body}
		{masterJS}
		{javaScript}
	</body>
</html>
```

There are a number of keywords inside curly braces in this file, and these are used to mark where specific application pieces will be located.

| Keywords |     |
| -------- | --- |
| *favicon* | The metadata tag to specify the favicon goes here |
| *title* | The title tag goes here |
| *metadata* | All the specified metadata tags go here |
| *masterCSS* | The list of added CSS files go here |
| *states* | States are CSS classes that define the initial state of the application |
| *body* | The body is the HTML that specifies the overall chrome for the application. This is stuff outside of the pages. It goes here. |
| *masterJS* | All the specified JavaScript files go here |
| *javaScript* | The generated JavaScript goes here |

---

#### `initialize`
This is the constructor for the application object. It is automatically called when you create the application object.

```javascript
initialize : function(ns)
```

| Parameters |     																		 |
| ---------- | --------------------------------------- |
| ns  			 | namespace for the application variables |

---

#### `addState`
Call this method to add a state class to the body tag of the HTML file. States are used to setup initial presentation states for the application. For example, a *login* state could configure the application header to display the login information, rather than a login button.

```javascript
addState : function(state)
```

| Parameters |									 |
| ---------- | ----------------- |
| state 		 | name of the state |

---

#### `addVariable`

Call this function to add a variable to the application. Variables will be added to the name space specified when the Application was constructed.

```javascript
addVariable : function(name, value)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 | name of the variable |
| value 		 | The value of the variable. This should be the native type, not a JSON string. |

---

#### `addURL`

Call this method to add a URL to the list of managed URLs. URLs will be available in `<namespace>.urls.<name>`

```javascript
addUrl : function(name, value)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 | name of the url |
| value 		 | actual URL itself |

---

#### `addConfig`

Call this method to add a configuration variable. Configuration variables will appear before the JavaScript files.

```javascript
addConfig : function(name, value)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 | name of the variable |
| value 		 | value of the variable |

---

#### `setBody`

Call this method to set the body file for the application. The body defines the overall chrome of the application. It should contain an element with the id `#pages` which specifies where the in the document pages are placed. It should also contain an element named *dialogs* for the dialogs

```javascript
setBody : function(file)
```

| Parameters |									 |
| ---------- | ----------------- |
| file 		 | path to the file, relative to the root of the application |

---

#### `addTemplates`

Call this method to add templates to the HTML file. The HTML file specified will be added to the output immediately after the body.

```javascript
addTemplates : function(file)
```

| Parameters |									 |
| ---------- | ----------------- |
| file 		 | path to the file, relative to the root of the application |

---

#### `addFileReplacement`

Call this method to add a file replacement. In addition to the curly braced keywords in the `master.html` file, user defined replacements can exist in either this file or in the body file. This function will replace the replacement with the passed name, with the contents of the file specified.

```javascript
addFileReplacement : function(name, file)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 | name of the replacement |
| file 		 | path to the file, relative to the root of the application |

---

#### `addStringReplacement`

Call this method to add a string replacement. In addition to the curly braced keywords in the `master.html` file, user defined replacements can exist in either this file or in the body file. This function will replace the replacement with the passed name, with the passed value.

```javascript
addStringReplacement : function(name, value)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 	 | name of the replacement |
| value 		 | replacement string |

---

#### `addJS`

Call this method to add JavaScript files to the application.

```javascript
addJS : function(files, dontBust)
```

| Parameters |									 |
| ---------- | ----------------- |
| files 		 	 | The array of JavaScript files. These should be relative to either the apps root, or /public for global files. |
| dontBust 		 | Set this value to true if the files should not be cache busted. Usually JavaScript files are cached busted. When the file is cache busted, the md5 hash of the contents will be added to the filename to force the file to be retrieved from the server whenever it has changed. |

---

#### `addCSS`

Call this method to add CSS files to the application.

```javascript
addCSS : function(files, dontBust)
```

| Parameters |									 |
| ---------- | ----------------- |
| files 		 	 | The array of CSS files. These should be relative to either the apps root, or /public for global files. |
| dontBust 		 | Set this value to true if the files should not be cache busted. Usually CSS files are cached busted. When the file is cache busted, the md5 hash of the contents will be added to the filename to force the file to be retrieved from the server whenever it has changed. |

---

#### `addPage`

Call this method to add a page to the application. Pages will be loaded on demand.

```javascript
addPage : function(spec)
```

| Parameters |									 |
| ---------- | ----------------- |
| spec 			 | Specification for the page |

The spec is an object with a number of fields specifying the details for this page.

| Fields |     |
| ------ | --- |
| name   | Name of the page as it will be referenced in the client |
| url 	 | Path to the page template file, an HTML file |
| javascript | Array of JavaScript files that will be loaded the first time a page is shown |
| css | Array of css files that will be loaded the first time a page is shown |
| dontPrune | Set this to true if the page should not be pruned. When a page is not pruned it will remain in the DOM even when it is not shown |

---

#### `addDialog`

Call this method to add a dialog to the application. Dialogs are conceptually very similar to pages, but function differently. Dialogs will be loaded on demand.

```javascript
addDialog : function(spec)
```

| Parameters |									 |
| ---------- | ----------------- |
| spec 			 | Specification for the page |

The *spec* is an object with a number of fields specifying the details for this dialog.

| Fields |     |
| ------ | --- |
| name   | Name of the dialog as it will be referenced in the client |
| url 	 | Path to the dialog template file, an HTML file |
| javascript | Array of JavaScript files that will be loaded the first time a dialog is shown
| css | Array of css files that will be loaded the first time a dialog is shown |

---

#### `addPanel`

Call this method to add a loadable panel to the application. Panels are sub-parts of an application that are not pages or dialogs, but managed separately. For instance, a page may need many sub-parts, each one standing alone. Panels are specified using a data structure with the following members

```javascript
addPanel : function(setName, spec)
```

| Parameters |									 |
| ---------- | ----------------- |
| setName		 | Name of a panel set where this panel will be used, must be a valid JavaScript identifier
| spec 			 | Specification for the page |

The *spec* is an object with a number of fields specifying the details for this panel.

| Fields |     |
| ------ | --- |
| name   | Name of the panel as it will be referenced in the client |
| url 	 | Path to the panel template file, an HTML file |
| javascript | Array of JavaScript files that will be loaded the first time a panel is shown
| css | Array of css files that will be loaded the first time a panel is shown |

---

#### `setTitle`

Call this method to set the title for the HTML document.

```javascript
setTitle : function(title)
```

| Parameters |									 |
| ---------- | ----------------- |
| title 		 | Title for the given page |

---

#### `addMetadata`

Call this method to add metadata tags to the output HTML.

```javascript
addMetadata : function(name, content)
```

| Parameters |									 |
| ---------- | ----------------- |
| name 		 | name of the metadata |
| content  | content of the metadata |

---

#### `setFavicon`

Call this method to set a favicon metadata tag to the HTML.

```javascript
setFavicon : function(url)
```

| Parameters |									 |
| ---------- | ----------------- |
| url 		 | url of the favicon |

---

#### `getHTML`

Call this method to get the HTML for the application. Because this process may have to wait for files to be loaded and processed, this is an asynchronous operation. The callback will be invoked with the contents of the HTML when this is complete. The HTML is ready to be sent to the browser.

```javascript
getHTML : function(callback)
```

| Parameters |									 |
| ---------- | ----------------- |
| callback 		 | function to call with the resulting HTML |

---

### Example

Here is example code for an application called destination/home. This application uses two features `account` and `header` as well as `Q` for promises.

```javascript
var application = require('application.js');
var account = require('../features/account/account.js');
var header = require('../features/header/header.js');

exports.buildApplication = function(req, res, callback)
{
	var session = req.session.get();
	var app = new application.SpaBuilder('DESTINATION');

	app.setTitle('home');
	app.setBody('apps/destination/home/templates/body.html');
	app.addCSS([
		'/destination/assets/css/common.css',
		'/destination/assets/css/fonts.css'
	]);
	app.addState('no-dialog');

	app.addJS([
		'/assets/js/lib/templates.js',
		'/assets/js/lib/ajax-service.js',
		'/assets/js/lib/translate.js',
		'/destination/assets/js/service.js',
		'/destination/assets/js/Controllers/Canvas.js',
		'/destination/assets/js/Views/Canvas.js'
	]);

	app.addDialog({
		name: 'signup',
		url: '/destination/features/header/dialogs/signup.html',
		javascript: [
			'/destination/assets/js/Views/Dialog.js',
			'/destination/assets/js/Controllers/Dialog.js',
			'/destination/features/header/assets/js/Views/Signup.js',
			'/destination/features/header/assets/js/Controllers/signup.js'
		],
		css: [
			'/destination/assets/css/dialogs.css',
			'/destination/features/header/assets/css/signup.css'
		]
		var promise = account(req, res, builder)
			.then(header.bind(this, req, res))
			.then(function(builder)
			{
				app.getHTML(callback);
			}).done();
}
```

## Feature Class
A feature is a set of build instructions where the required assets such as templates, js and css are under a single directory. All the instructions to build this part of the application use paths relative to the path of the feature’s javascript file. Use the Feature class to create a feature.

The methods of the Feature class mirror methods in the Application class, but any relative paths specified in any of these methods will be modified to point to the feature directory.

The Feature class is implemented as a convenience, so that paths do not need to be duplicated multiple places, and so that the feature can be more easily relocated.

---

#### `initialize`

This is the constructor for the feature.

```javascript
initialize : function(app, path)
```

The path should be absolute rooted off the app directory, e.g.

```javascript
var admin = new Feature(app, '/horizon/features/pages/admin/');
```

| Parameters |									 |
| ---------- | ----------------- |
| app        | Application object that this feature is a subset of |
| path       | Path to the feature root |

---

### Example

```javascript
var Q = require('q');
var Feature = require('feature').Feature;

module.exports = function(req, res, app)
{
	var admin = new Feature(app, '/horizon/features/pages/admin/');

	admin.addPage({
		name: 'admin',
		url: 'templates/admin.html',
		javascript: ['assets/js/Controllers/Admin.js', 'assets/js/Views/Admin.js'],
		css: []
	});

	admin.addPanel('admin', {
		name: 'users',
		url: 'panels/users.html',
		javascript: ['assets/js/Controllers/Users.js', 'assets/js/Views/Users.js'],
		css: []
	});

	admin.addDialog({
		name: 'edit-user',
		url: 'dialogs/edit-user.html',
		javascript: [
			'/horizon/assets/js/Views/Dialog.js',
			'/horizon/assets/js/Controllers/Dialog.js',
			'assets/js/Views/EditUser.js',
			'assets/js/Controllers/EditUser.js'
		],
		css: ['/horizon/assets/css/dialogs.css', 'assets/css/edit-user.css']
	})

	return Q(app);
}
```

Notice that all the files local to the feature are specified with relative paths, while those that are outside of the feature, such as shared JavaScript and CSS files are specified with an absolute path.

This example is implemented using promises, which allows the main application to include this feature as part of a promise chain.

```javascript
var promise = account(req, res, app)
	.then(header.bind(this, req, res))
	.then(admin.bind(this, req, res))
	.then(function(app)
    {
       app.getHTML(callback);
		}).done();
```

## Services
Unlike building an application, which relies on a callback to provide the result, service functions must return a Q promise that will be fulfilled when the service function is complete. This makes it easier for the service router to capture errors and return a properly formatted response. Server responses are assumed to be in JSON.

Here is an example services, this would be called by posting to the url: `/sample/services/user/login`

```javascript
exports.login = function(req, res)
{
	var user = new User();
	var session = req.session.get();
	var email = req.body.email;
	var password = req.body.password;

	return user.login(email, password)
		.then(function(user)
		{
			if (user === false)
				return {success: false, message : 'invalid login'};
			else
			{
				res.cookies.set('identity',
					encryptCookie(user.user.emailAddress, user.user.password));
				session.user = user.user;
				return {success: true, result: user.getIdentity(), identity: user.getIdentity()};
			}
		}.bind(this));
}
```

### Standard Responses

Sapphire applications are written with a standard response format in mind. Responses are in JSON, with the top level items being:

| Repsonse |     |
| -------- | --- |
| success  | Will be true or false if the function succeeded. Results that return an empty set should be considered successful. Only problems with the request like missing data, or database errors, should be considered failures |
| result   | This is the result of the service call. It can be any data type |

In addition to these two standard members, others can be added to the top level of the response. These can be intercepted in the client to look for global level changes, like the user identity changing.

## Directory Organization

The directory structure for sapphire is organized like this:

* **node_modules/** contains all the required packages as well as the sapphire specific middleware and classes.
* **node_module/config/** contains the environment configuration files.
* **public/assets/** the standard assets available for all sapphire applications.
* **apps/** applications go here.

Each application also has a directory structure:

* **assets/** static assets for your application:
	* js
	* css
	* images
	* pages
	* panels
	* dialogs
* **\*\*/** sub application directories
* **features/** features go here
* **services/** services go here
* **node_modules/** needed packages go here
* **templates/** html template files


The directory structure for features is similar to applications:

* **assets/** static assets for your application
* **templates/** html template files