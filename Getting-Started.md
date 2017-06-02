First - see [Installation](https://github.com/damyon/scrats/wiki/Installation) to install the scrats binary.

Once you have scrats installed you can start writing tests.

A scrats test is a javascript file that uses [Mocha](http://mochajs.org/) and [Expect.js](https://github.com/Automattic/expect.js).

Lets start with a simple example.

Say we wanted to test the website Google. We can write a file named google.feature:

    // google.feature
    describe('Google search page test', function() {
        it('The google search page should have a title', async function() {
            var title = await reader.getPageTitle();

            expect(title).to.be('Google');
        });
    });

We can run the test by invoking the scrats command with the right arguments. (If you have installed google-chrome to a non-standard place use the -c argument to specify the location).

    $scrats -f google.feature http://www.google.com/
    # Execute test suite: google.feature on site: http://www.google.com/
    1..1
    ok 1 - The google search page should have a title
   
What happened? You should have seen a chrome window open, the google search page would have loaded and then the window would have closed.

Behind the scenes more stuff happened. A chrome extension was built containing the testing framework and your specific feature test file, a new google chrome profile was created in a temporary directory - and then chrome was launched with this extension installed. The extension loaded the url, executed the tests and then closed the browser when the tests were complete. Test results were collected from console.log statements and reformatted for display to your terminal. This is what scrats does! The thing that makes it unique is it exposes an API for simulating a screen reader that you can use in your tests. This is the "reader" variable used in the test file above.

See [ScreenReader](https://github.com/damyon/scrats/wiki/ScreenReader) for a description of this API.