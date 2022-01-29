 - define blocking wait function with signature `void f()`
 - define event handler function with signature `void f()`
 - construct instance of cAwait
 - register blocking wait function and associated event handler functions using non-blocking cAwait() method
 - start event manager by calling blocking method cAwait::run()

Alternatives to registering functions with signature `void f()`

 - Use a functor.  That is a class with a method `void operator()()`
 - Use a lambda.  This looks like `[]{ ...code... }`
 - Use a lambda to run a class method.  `[this]{ method(); });`