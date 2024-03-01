# Special screens `_rmx_error` and `_rmx_errorFallback`

If the app runs into a Mix error, and one of the special screens is defined and enabled, it is pushed to this screen which gets details about the error as parameter. Error screens are not used by default. The client needs to set the client variable `enable_error_page` to `true` in order to enable this feature. If disabled, the client receives app errors via the Track protocol (or however it connects to the server/VM otherwise), and is responsible for dealing with errors.

The screen `_rmx_error` can be defined by the user and takes precedence over `_rmx_errorFallback`. The screen `_rmx_errorFallback` is part of the stdlib and always defined. These screens must be defined as modules (i.e. not as slates).

It is possible to disable either screen by setting a client variable in the environment:
 - `client_no_rmx_error=true` disables `_rmx_error`
 - `client_no_rmx_errorFallback=true` disables `rmx_errorDefault`

In agents and in the builder REPL the error screens are automatically disabled.

The screen gets two parameters:
 - `message`: this is a string with the error message of the failure
 - `details`: this is an object which might contain
   * `code`: a (string) error code - often the empty string
   * `message`: again the error message
   * `mixStack`: the Mix backtrace as array of tuples
   * `goStack`: the Go backtrace as array of strings

Possible reactions of the error screen:
 - "Go back": pops the error screen away and thus uncovers the screen that ran into the error
 - `viewstack.switchCaller(1,viewstack.getRequest(1))`: this statement pops the error screen away, and creates the erroneous view anew with the same parameters as before
 - `viewstack.load(viewstack.getRequest(viewstack.length()-1))`: this statement restarts the app on the server, with exactly the same parameters as before

