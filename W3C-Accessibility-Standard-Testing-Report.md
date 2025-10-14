# Accessibility Testing within the Project
The third party used to assess the web application's (WA) against [W3C Accessibility Standards (WAS)](https://www.w3.org/WAI/standards-guidelines/) is Axe, a development tool developed and maintained by [Deque Systems](https://www.deque.com/axe/devtools/). Axe uses cypress tests to generate a report on the project to see if it meets the WAS. This was chosen due to it's simplistic integration into the React frontend. The report will be generated in the Axe Developer Hub under the Dayvit's Github account.
# How to Run the Test
The code needed within the project to run an Axe test is commented out to allow Cypress Coverage Report (CCR) to function as it runs on Electron and the Axe can only report on chromium cypress tests.
## Code that needs to be enabled to run Axe
- In cypress.config.js a TODO commented labels the section of code to be enabled
- In e2e.js a TODO is also labeled there

## Cmd Lines to Run the test
1. Run backend through main.java
2. Run the front end with `npm run dev`
3. Run `npx cypress run --headed --browser=chrome in another terminal`

# Testing Results
The report below shows 17 issues in the branch "Mailslurp Still working. Found Bug with reset password" which is the latest branch that has fixed cypress tests, report coverage, and Axe working. It shows 17 issues where 16 are colour contrast issues and 1 HTML list issue.

<img width="627" height="157" alt="image" src="https://github.com/user-attachments/assets/41f325b5-a047-44f7-afbd-9d408a5a42cd" />
<img width="727" height="127" alt="image" src="https://github.com/user-attachments/assets/ca643b83-8772-4dcf-a673-2467d50d7f8b" />

Some common colors that need changing are:
- Whites and Oranges
<img width="738" height="108" alt="image" src="https://github.com/user-attachments/assets/be5108f8-b40a-4474-9f9e-3bd0c955f9f2" />

- Orange and redish whites and pinkish whites
- Different Shades of whites
- White and green
<img width="679" height="190" alt="image" src="https://github.com/user-attachments/assets/a0bf0b4a-f92a-4a27-8140-a3dfdb3a339d" />


- Whites and reds
<img width="678" height="89" alt="image" src="https://github.com/user-attachments/assets/9c63e833-758f-4518-9394-f1f35d5619a0" />


Pages and Components that requires new colours
- The enter button in the Login Page
- The heading of the dashboard
- The heading of manage activity
- Toastify Elements in all pages
- Submit button in Forget Password Page
- Back button in Forget Password Page
- Enter and Back button in Register Page
- "Email is required", "Please enter a valid email address", "Password is required", "Password must include a special character", and other list elements in Register Page that checks user input.

The other issue found through Axe test is the lists made in the dashboard where `<ul> and <ol> must only directly contain <li>, <script> or <template> elements`.