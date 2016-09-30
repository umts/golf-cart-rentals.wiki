## Meeting 9/30
No more separate Department Table

Group has permissions, User has Groups, User has permissions through Groups

😵 Department Table ‼️ 🔫 

Permissions
- specific to groups

Groups
- Admin (e.g.)
 - Financial
 - Front Staff
 - Admin of all Admins
- Customers (e.g.)
 - Department

User
- The Generic User (e.g.)
 - Jane Doe
 - Hotel
 - ISOM

New Reservation Process (Admin View)
 As an admin...
 1. I login
 2. find a customer
 3. click reserve button within customer page
 4. receive a pre-populated form from the rental:new

## What functionality we need...
### Purging and Cleaning db
- Add admin group and department group + test users
- Add a column in Users table; description or pick up/drop off with string for department users

### Login
- User login feature (Look At EBiz) UI
 - One login for UMass affiliated users
 - One login for Guest users 
- Web service call to Flex to add users when logged in through Shibb or UMass login (automagically)

### User Search
- User index Controller/ page /the usual~
- Featuring Index of table of all users
 - filters by Group for Departments and Customers
 - Bootstrap auto filtering would be spiffy (dynamic search) else go for a page refresh.

### Scheduling Rentals
- Remove btn from home#index
- users/id/1 should have schedule a rental btn on the top
- correctly pass params into the rental#new form
- modify form to correctly pre-populate fields
- if user is a...
 - department, add drop off and pick up fields for front staff to note (not necessarily associated with a user from the User table)
 - users, have the relevant fields not like departments
 - make sure to correct the rental_params to accept nil options and such for differences between a department and a user.
