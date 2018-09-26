This page documents the current and future plans for developing this acceptance testing system.

# Current goals
* Include example tests that are passing for each of the examples on https://www.w3.org/TR/wai-aria-practices-1.1/
* Freeze the API and release a stable version 1.0

# Future goals
* Provide more functions on the screen reader that map to the real way that screen readers are used in practice
* Provide more seamless automatic waits for interaction

# Things to avoid
* Prevent some non realistic searching (e.g. searching the entire page)
* Prevent access to DOM nodes in tests (it is no longer a screen reader test if you can use the DOM)