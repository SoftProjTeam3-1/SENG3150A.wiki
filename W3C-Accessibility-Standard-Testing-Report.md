# Accessibility Testing within the Project
The third party used to assess the web application (WA) against [W3C Accessibility Standards (WAS)](https://www.w3.org/WAI/standards-guidelines/) is Axe, a development tool developed and maintained by [Deque Systems](https://www.deque.com/axe/devtools/). Axe uses cypress tests to generate a report on the project to see if it meets the WAS. The report will be generated in the Axe Developer Hub under the Dayvit's Github account.
# How to Run the Test
The code needed within the project to run an Axe test is commented out to allow Cypress Coverage Report (CCR) to function as it runs on Electron and the Axe can only report on chromium cypress tests.
## Code that needs to be enabled to run Axe
- In cypress.config.js a TODO commented labels the section of code to be enabled
- In e2e.js a TODO is also labeled there

## Cmd Lines to Run the test
1. Run the front end with `npm run dev`
2. Run `npx cypress run --headed --browser=chrome in another terminal`

# Testing Results
<img width="2308" height="627" alt="image" src="https://github.com/user-attachments/assets/41f325b5-a047-44f7-afbd-9d408a5a42cd" />
