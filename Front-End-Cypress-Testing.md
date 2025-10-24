# How the Frontend testing was implemented
Cypress was implemented to run tests due to its use in the industry and ability to run E2E tests.
## Cypress Test Install for Mailslurp.
- Some tests require installing mailslurp.
1. `npm install --save-dev cypress-mailslurp`.
2. `npx run cypress open`.

## Run W3Schools Accessability test
1. Run the front end with `npm run dev`.
2. Run `npx cypress run --headed --browser=chrome in another terminal`.

## Coverage Report Generation
1. Ensure that Axe is commented out in e2e and cypress config files.
2. Run the front end with `npm run dev`.
3. Run `npm run cypress:report` in another terminal.

# User Story E2E tests implemented
## Activity Manager
- Create an Activity
- Delete an Activity
- Create Activity Category
- Delete Activity
- Read and Update Activity
## Login and Registering
- Login with existing user (Student Mendes account)
- Register with (Joe Bloggs) 
## Password Reset
- Currently only sending and verifying the code is working
- Resetting the password does not currently work on main
- Mailslurp was used under the seng3150.project1@gmail.com to receive the verification code but is now pout of free uses.
- Currently Mailslurp works under the dannydavino6@gmail.com account
## Dashboard
- Create two Training Sessions
- Create a Game Session
- Add Activities to Sessions
- Reorder Activities
- Delete Activities
- Get Total Time of Session
- Write Notes for a Session
- Edit Notes for a Session
- Check if Sessions and Notes Save

<img width="745" height="759" alt="image" src="https://github.com/user-attachments/assets/8e5811ed-67f4-451a-95a8-0b75bd4098c3" />
