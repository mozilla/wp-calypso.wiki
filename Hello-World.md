First [get setup with Calypso locally](https://github.com/Automattic/calypso-pre-oss#installing-and-running) if you haven't already...

Load [http://calypso.localhost:3000](http://calypso.localhost:3000) in your browser. All good? Cool, before moving on let's enable debugging. With Calypso loaded in your browser open the console and send the following command:

```javascript
localStorage.setItem( 'debug', 'calypso:manage' );
```

You have to run this command only once. Now let's get coding our Hello World.


# Create Route

Creating a new route is composed by four steps:

1. Add feature in `config/localhost.json` and `config/development.json`
2. Add the controller logic in `client/my-sites/controller.js`
3. Setup the route in `client/my-sites/index.js`
4. Reload


### 1. Add feature

First thing is to enable your new feature in Calypso. We'll do that by opening `config/localhost.json` and adding a new feature entry:

```
"manage/hello-world": true
```

Do the same to `config/development.json`.

### 2. Add the controller logic

Open `client/my-sites/controller.js`. Here you can find the various functions that get called at each specific route. Let's add our own!

Create a new function within `module.exports` in the controller called `helloWorld` with the `context` argument:

```javascript
helloWorld: function( context ) {
	debug( 'Hello, world?' );
}
```

And make sure the `debug` function has been imported at the top of the file with:

```javascript
var debug = require( 'debug' )( 'calypso:manage' );
```

### 3. Setup the route

We are going to add a Manage feature, so open `client/my-sites/index.js` and within the main function add your route handler:

```javascript
if ( config.isEnabled( 'manage/hello-world' ) ) {
	page( '/hello-world', controller.siteSelection, controller.helloWorld );
}
```

`page()` will set up the route `/hello-world` and run some function when it's matched. We are passing the siteSelection function from the controller: one that initializes the site selection area, the other is our new function.


### 4. Reload

Now restart the server doing:

* `make clean`
* `make run`

We are ready to load `calypso.localhost:3000/hello-world`! Your console should respond with `calypso:manage Hello, world?` if everything is working.

----

# React Component

Now let's build a React component. To create a React Component you need a few steps:

1. Create files and folder structure inside `client/my-sites`
2. Make package.json
3. Make JSX
4. Hook up controller


### 1. Create files and folder structure

Create a directory called `hello-world` in `client/my-sites` and start an empty file `hello-world.jsx`, together with a `package.json` file describing the file and setting up the dependencies. 

You can run these three commands on the terminal from within your local calypso folder:

```
mkdir client/my-sites/hello-world
touch client/my-sites/hello-world/hello-world.jsx
touch client/my-sites/hello-world/package.json
```

### 2. Make package.json

Edit the `package.json` file and put:

```
{
  "name": "hello world",
  "version": "0.0.0",
  "private": true,
  "main": "hello-world.jsx",
  "dependencies": {
    "react": "0.11.2" // Check this is the version being used on a real component
  }
}
```

### 3. Make JSX

Now let's build the `hello-world.jsx` file. Start by setting the comment header (needed for React to correctly parse the jsx file) and require React, and create an empty class named after our feature:

```javascript
/** @jsx React.DOM */

/**
 * External dependencies
 */
var React = require( 'react' );

module.exports = React.createClass({

});
```

Cool. Let's make the React class render something for us. We'll do that by adding a `render()` method with some return values inside the `React.createClass` object:

```javascript
render: function() {
	return (
		<div className="main" role="main">
			<h1>Hello, World!</h1>
		</div>
	);
}
```

Put together, your `hello-world` file should look like:

```javascript
/** @jsx React.DOM */

/**
 * External dependencies
 */
var React = require( 'react' );

module.exports = React.createClass({
	render: function() {
		return (
			<div className="main" role="main">
				<h1>Hello, World!</h1>
			</div>
		);
	}
});
```

### 4. Hook up controller

Time to hook this up with our controller function. Open `client/my-sites/controller.js`. Remove the `debug` function and instead enter the following:

```javascript
helloWorld: function() {
	var HelloWorldComponent = require( 'my-sites/hello-world' );

	/**
	 * Render hello world...
	 */
	React.render(
		React.createElement( HelloWorldComponent ),
		document.getElementById( 'primary' )
	);
}
```

In `HelloWorldComponent` we are getting our jsx file. We then instruct React to render a component using `HelloWorldComponent` in `#primary`, an element that is already on the DOM.

(If you want to see where `#primary` is created open `client/layout/index.jsx`.)

### Ok, ready?

Run `make run` if it wasn't already running, and load [http://calypso.localhost:3000/hello-world](http://calypso.localhost:3000/hello-world) in your browser and you should see "Hello, World!" on the page. Happy calypsoing!