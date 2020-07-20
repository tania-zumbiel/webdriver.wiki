
Nightwatch uses the WebDriver API to perform the browser automation related tasks, like opening windows or clicking links.

1. **To install the latest version of nightwatch** and save it as a devDependency in your package.json, run the following:

`npm install nightwatch --save-dev`

2. **Install WebDriver** (chromedriver)

`npm install chromedriver --save-dev`

3. **Download** credentials.js file and place it to tests/testUtils/ folder

In the credentials.js file, point `pageUrl` to the environment where you would like to run the tests. `http://localhost:3000` is a default value

A configuration file nightwatch.conf.js  contains all the necessary settings for the available browser drivers, including setup for running with Selenium Server. The tests are running in headless mode by default. If otherwise is desired in order to start the browser and observe the automated testing process, remove the following lines from nightwatch.conf.js:  

    chromeOptions: {
	              'args': ['--window-size=1920,1080','--start-maximized', '--headless', '--disable-gpu']
	            },
	              binary: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome'

The changes need to be reversed before committing the file back to GitHub.

**To run tests locally**, the following commands can be used:  

`npm test -- --tag travis` (automated checks to verify that pagination, navigation links and user roles privileges work; no test data is created when this test suite is running). 

`npm test -- --tag e2e` (automated checks that are based on adding basic test data through UI – creating a test device type, device, profile, alert group and adding a test shipment and checking if it functions properly, verifying that main controls, navigation and filters work). 

`npm test -- --tag cleanUp` (removes data that was created during the e2e test suite run).

`npm test -- --tag prodUT` (automated checks that run on production environment and verify main user role (admin, power user, user) privileges and access to different parts of the app for every user level; no test data is created when this test suite is running).

`npm test -- --tag docs` (verifies that the support page and all the documents load and work for different users). 

a few tags can be used combined in one command to start a few test suites at once:  

`npm test -- --tag e2e --tag travis`

Using `npm test` is not recommended as it will trigger all existing tests to run at once

