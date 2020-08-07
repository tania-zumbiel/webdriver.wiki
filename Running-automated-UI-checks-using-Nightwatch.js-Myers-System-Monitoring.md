
Nightwatch uses the WebDriver API to perform the browser automation related tasks, like opening windows or clicking links.


1. **To install the latest version of nightwatch** and save it as a devDependency in your package.json, run the following in the /ui-tests folder:

`npm install nightwatch --save-dev`

2. **Install WebDriver** (chromedriver)

`npm install chromedriver --save-dev`

3. **Download** credentials.js file and place it to tests/testUtils/ folder

In the credentials.js file, point `pageUrl` to the environment where you would like to run the tests. `https://myers-develop-eps.onlosant.com/` is a default value

A configuration file nightwatch.conf.js  contains all the necessary settings for the available browser drivers, including setup for running with Selenium Server. The tests are running in headless mode by default. If otherwise is desired in order to start the browser and observe the automated testing process, remove the following lines from nightwatch.conf.js:  

    chromeOptions: {
	              'args': ['--window-size=1920,1080','--start-maximized', '--headless', '--disable-gpu']
	            },
	              binary: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome'

The changes need to be reversed before committing the file back to GitHub.

**To run tests locally**, the following commands can be used:  

`npm test -- --tag e2e` (automated checks that are based on adding basic test data through UI – creating a new area in the hierarchy, adding a new test address to test managing notifications and checking if it functions properly, verifying that main controls, navigation and buttons work). 

a few tags can be used combined in one command to start a few test suites at once:  

`npm test -- --tag e2e --tag travis`

Using `npm test` is not recommended as it will trigger all existing tests to run at once

