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

We can run the test by invoking the scrats command with the right arguments.

    $scrats -f google.feature http://www.google.com/
    # Execute test suite: google.feature on site: http://www.google.com/
    1..1
    ok 1 - The google search page should have a title
   
What 