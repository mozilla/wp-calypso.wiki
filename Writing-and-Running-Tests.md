## Running Tests

Before you make a Pull Request, it's a good idea to run the test suite to make sure things are still working at least as well as they were before you started. In your branch, run:

`make test`

If there are failures, you may have introduced a bug by accident. More commonly, you might have changed behavior that the tests were using, although your changes might be perfectly fine. In that case, take a look at the test files and see if you can make the tests pass. Sometimes this requires editing your commits to make things like [stubbing and spying](#whats-a-spy) easier.

## Writing Tests

When adding new objects and methods, it's a good idea to write tests for them. The discussion around testing is large and varied, but two of the largest benefits of writing tests are:

1. It helps make sure your methods do what you intend them to do.
2. It helps prevent future code from breaking your methods accidentally.

An additional benefit is that it helps you to write code that is easier to read and more modular.

If you'd like to learn more about testing, Ben Cherry has a [good summary of techniques](http://www.adequatelygood.com/Writing-Testable-JavaScript.html) on his blog and A List Apart has [a good (long) article](http://alistapart.com/article/writing-testable-javascript) on the modularization aspect.

### Guidelines

Some guidelines which I suggest:

1. Keep your tests as short as possible.
2. Use only one assertion per test.
3. If a group of tests shares the same conditions, surround the group with a `describe` block and a `beforeEach`.
4. Write lots of tests, even for aspects of a function which seem simple. There's definitely the possibility of writing too many tests, but if you're unsure, err on the side of more.
5. Don't repeat tests. This sounds obvious, but if method `methodA()` returns the results of calling method `methodB()`, there's no reason to test the return value of `methodA()` and the return value of `methodB()` for the same input. Rather, test that `methodA()` **calls** `methodB()` (using a [spy or stub](#whats-a-spy)) and test that `methodB()` returns the expected value. This becomes more valuable with methods that call many other methods.
6. When you're writing tests for a method, write all the tests you can think of as [pending tests](#pending-tests) before you implement any of them (although you can add more later). This helps to define, in sentences, what your method should do before you get caught up in how to test it.

### What's a Spy?

Spies, stubs, and mocks are a very useful technique to let a test run in exactly the way you want and test only the features you want to test.

Read all about them in [Sinon's Documentation](http://sinonjs.org/docs/).

TL;DR: 

1. A spy can determine if a method is called, how often, and with what arguments. 
2. A stub is a spy that also replaces the function it's spying on, allowing it to return specific data. 
3. A mock is a stub that expects certain arguments.

### Test File Structure

In newdash-static, the tests are under the `test/` directory. Within there, they are grouped much in the same way as the classes they are testing. So, the file `test/collections/base.js` tests the methods defined in `app/collections/base.js`.

If you add a new test in the `test/` directory, it should be run automatically by `grunt test`.

### Tests and Assertions: Mocha, Chai, and Sinon

The tests use the [Mocha](http://visionmedia.github.io/mocha/) test runner and the [Chai](http://chaijs.com/) assertion library. I suggest using Chai's `expect()` syntax, but it also supports `should()` and `assert()`.

So you could write:

```javascript
var chai = require( 'chai' );
var Thing = require( '../../app/models/thing' );

describe( 'Thing', function() {
  describe( '.myFunction()', function() {
    it( 'returns the correct value', function() {
      var thing = new Thing(),
        value = thing.myFunction();
      chai.expect( value ).to.equal( 7 );
    } );
  } );
} );
```

As mentioned [above](#whats-a-spy), you can use the Sinon library for spies. We have included the [Sinon-Chai](https://github.com/domenic/sinon-chai) assertions so you can write things like:

```javascript
...
var mySpy = sinon.spy( thing, 'methodB' );
thing.methodA(); // calls methodB( 'foo' )
chai.expect( mySpy ).to.have.been.calledWith( 'foo' );
...
```

### Pending Tests

Any test you write without a function will be considered "pending" during a test run to help you remember to implement it later. For example:

```javascript
...
define( 'myFunction()', function() {
  it( 'does something' );
  it( 'does another thing' );
} );
...
```

### Async Tests

So what about when you need to test something that returns a Promise or is on a timeout?

The `it()` method of mocha actually has one argument, called `done`, which is a function to complete the test. So...

```javascript
define( 'myFunction()', function() {
  it( 'does this async thing', function( done ) {
    myFunction().done( function( result ) {
      if ( result === 'expected thing' ) {
        done();
      }
    } );
  } );
} );
```