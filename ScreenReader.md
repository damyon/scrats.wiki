The ScreenReader API is the entire point of this test suite. By limiting us to functionality that is available to screen readers - it will force developers to think about creating a website that is not just functional for screen readers - but is actually nice to use. If it is hard to write these tests - it's probably a sign that your website is hard to use.

# Types
## ScreenReader
ScreenReader is the class you use to interact with the API. An instance of this class is created for you before your test is run and is available through the "reader" global variable.

## NodeWrapper
Whenever a function in the ScreenReader API requires or returns a node from the accessibility tree - it is wrapped in a "NodeWrapper" class. This class is meant to be opaque and you should not ever have to know what is inside it. This is intentional so that you don't get access to more information and functionality than a screen reader would normally have (no DOM, no CSS selectors etc).

# Methods
A note about methods. The ones marked async actually return a Promise - but you can just wait for the promise with "await" because this is Chrome 59 and we are allowed to have nice things.

## getFocus (async)
This function returns a NodeWrapper representing the node in the accessibility that currently has focus. Will return undefined if no node currently has focus.
Params
- None
Return
- NodeWrapper|undefined

## getPageTitle (async)
This function returns the title of the current page. Will return undefined if the page has not defined a title.
Params
- None
Return
- string|undefined

## findInPage (async)
This function searches the accessibility tree for the first node matching the search criteria. Will return undefined if there is no match. Note: regexes are supported for name searches.

An example of a search is: { name: /Home/, role: 'link'}
Params
- Object containing attribute name/values. 
Return
- NodeWrapper|undefined

