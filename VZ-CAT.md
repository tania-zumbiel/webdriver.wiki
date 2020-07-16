
Nightwatch uses the WebDriver API to perform the browser automation related tasks, like opening windows or clicking links.

1. **To install the latest version of nightwatch** and save it as a devDependency in your package.json, run the following:

`npm install nightwatch --save-dev`

2. **Install WebDriver** (chromedriver)

`npm install chromedriver --save-dev`

3. **Download** credentials.js file and place it to tests/testUtils/ folder

In the credentials.js file, point `pageUrl` to the environment where you would like to run the tests. `http://localhost:3001/` is a default value

A configuration file nightwatch.conf.js  contains all the necessary settings for the available browser drivers, including setup for running with Selenium Server. The tests are running in headless mode by default. If otherwise is desired in order to start the browser and observe the automated testing process, remove the following lines from nightwatch.conf.js:  

    chromeOptions: {
	              'args': ['--window-size=1920,1080','--start-maximized', '--headless', '--disable-gpu']
	            },
	              binary: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome'

The changes need to be reversed before committing the file back to GitHub.

**To run tests locally**, the following commands can be used:  

`npm test -- --tag teams` (automated checks to verify that main controls, navigation and filters work; also check all existing user role privileges and access to different parts of the app for every user level. No test data is created when this test suite is running). 

`npm test -- --tag e2e` (automated checks that are based on adding basic test data through UI – creating a test deployment, deploying to test assets, deleting deployment, creating new location and customer, applying newly created data to an existing test device, verifying alarms and assets filters). 

`npm test -- --tag cleanUp` (removes data that was created during the e2e test suite run). 

or a few tags can be used combined in one command, so the tests run one after another:  

`npm test -- --tag e2e --tag teams`

Using `npm test` is not recommended as it will trigger all existing tests to run at once

