# Quality Assurance
---

### Methods
- Regression Testing
- Unit Testing
- Peer Programming
- User Testing
- Continuous Integration 

##### Regression Testing
To avoid unwanted changes in the product whilst we were adding other features we implemented a regression testing system. We used Snapshot testing with Jest to do this. The way this works is Snapshot records a render of the entire component getting the snapshot and saves it into a folder alongside the test suite. Every time the tests are run it compares a new render against the saved file and the test fails if they don't match. This brings any unwanted changes to the developers attention. If the changes are wanted the saved snapshot is overwritten.

##### Unit Testing
We ran our unit tests using jest and a API called react-test-renderer. This would render our components in the same sort of way snapshot would but allow us also access components internal state. Using this we were able to test all components and screens would initialise with the correct values.
There were issues with this system though:
- Firstly all global variables had to be redefined in tests so that they would be accessible for the tests.
- There was a refresh variable used in multiple components that was impossible to re-implement in the tests, so was commented out for testing purposes. This made a split between the branches, so merging to master wasn't possible anymore for the test branch. 
- There was a large amount of coupling between components that made it impossible to test certain interactions between components as both would have to be defined in the component renderer for it to work

So Unit tests exist on the testing branch, but cannot be merged into master due to changes made for tests to run. Regression tests are merged into master and can be ran on that as do not require state rendering, so don't require code changes

###### Test Running
As we used jest for both instances of testing, we were able to run all of the test from command line with a single command. Running jest or npm test would make jest find all test files in the app directory and execute all ".test.js" files it found.

##### Peer Programming
When opportunities arose, two team members would work together to get components to work. This style of work lead to faster work as they could bounce solutions of each other. This was for parts of the Facebook login system. This code didn't need refactored later on was already up to a standard that the two members both wanted. If we had more opportunities to use peer programming we could have further tested it's success throughout the code but due to absences there was rarely opportunities

##### User Testing
We gave the client the use of the app whilst still developing so they could use it and see what they found and wanted changed, below is the full feedback sent back, as pdf and spreadsheet:

[Customer Feedback pdf](uploads/80088ef3bc42a11eec9f86f6464add81/testing_feedback_ver_1.1.pdf)

[Customer Feedback spreadsheet](uploads/1ac3ce4cf2422ad57f2ac2cac5adf266/testing_feedback_ver_1.1.xlsx)
 
Contained in the file is also our response to the feedback and what changes were made.

##### Continuous Integration (CI)
After months of hard work trying to get CI to work with expo, (Proof of this can be seen in the continuous-integration branch) we finally managed to get it working via cloud in the last few days. Unfortunately we couldn't figure out how to generate a local build through CI, so we instead ran all test manually after every commit.