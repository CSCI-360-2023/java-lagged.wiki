The most architecturally significant use cases are Creating an Account, which is used as a basis for other use cases such as Login and Log out, and Purchase a Ticket, which is the main purpose of the website.

# Creating an Account
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Creating an Account
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to create an account to use this software<br>College of Charleston: wants to track the number of people using this software
Preconditions | The ticketing software is running and executing normally<br>There is space in the database to store the login information of another account
Success Guarantee | A new account is successfully created
Main Success Scenario | 1. User navigates to the “Create Account” button<br>2. User enters a valid username and password that has at least one Uppercase letter, one lowercase letter, a number, special character, and a minimum of 10 characters<br>3. The user will be prompted to verify their identity through a 3rd-party authenticator<br>4. The system creates a new account and automatically logs the user into it
Extensions | 2a. The user enters an invalid username or password<br>* The user will be informed that their username/password is invalid and prompted to enter a new one<br>3a. Two-factor authentication fails to validate the identity of the user<br>* The system will display an error to the user<br>* The user will be prompted to reattempt two-factor authentication<br>4a. The system fails to create a new account<br>* An error will be reported to the user and to the System Administrators<br>* The user will be directed to try creating another account
Special Requirements | Java<br>Two-Factor Authentication
Technology and Data Variations List | 2a. A password verifier that will ensure all passwords meet the minimum password requirements<br>3a. A 3rd-party authenticator app that can be used for two-factor authentication<br>4a. Database that can store account information for users
Frequency of Occurrence | Almost continuously
Miscellaneous | What application should be sued to facilitate two-factor authentication?

</div></b><!--EndFragment-->
</body>
</html>

# Login
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Login
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to log into their account
Preconditions | The ticketing software is running and executing normally<br>The user already possesses a valid account
Success Guarantee | The User enters their login information accurately<br>The system successfully validates the login information and grants the user access to their account
Main Success Scenario | 1. User navigates to the login button<br>2. On the login screen, the user enters their username and password<br>3. The system checks the username and password and recognizes them as valid<br>4. The user is granted access to their account
Extensions | 2a. The user attempts to login with incorrect login information<br>* An error is reported to the user<br>* The user is allowed to try and input their login information up to 5 times<br>* If 5 attempts are exceeded, the user will be directed to reset their login information<br>3a. The system fails to recognize the username and password as valid (even though they are)<br>* An error is reported to the user<br>* The user will be prompted to re-enter their login information<br>* If the error persists, the user will be directed to reset their login information or submit a bug report to the system<br>4a. The user is not granted access to their account<br>* The system will log the error and direct the user to try and login again<br>* Repeated failed attempts will signal the System to contact the Administrators about the error
Special Requirements | Java
Technology and Data Variations List | 2a. A database that can be used to store and verify login information
Frequency of Occurrence | Almost continuously
Miscellaneous | Will login need to use the same 2-factor authentication as creating an account?

</div></b><!--EndFragment-->
</body>
</html>

# Search for a Play
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Search for a Play
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to find a specific play<br>College of Charleston: wants to sell tickets for that specific play
Preconditions | The ticketing software is running and executing normally<br>There exists some play in the System that the user wants to find
Success Guarantee | The user’s desired play is successfully found
Main Success Scenario | 1. The user navigates to the search bar<br>2. The user searches for the desired play using some criteria (i.e. name, date, etc.)<br>3. The system returns the correct play that the user desired
Extensions | 3a. The system fails to return the correct play that the user desired<br>* The system will report to the user that 0 results were found for their query<br>* The user will be prompted to attempt a new query or else search for a new play entirely
Special Requirements | Java
Technology and Data Variations List | 1a. A search bar where the user can enter in some criteria and have the database return all plays matching that criteria
Frequency of Occurrence | Almost continuously
Miscellaneous | How should the returned plays be sorted and displayed to the user?<br>How many plays should be displayed to the user at once?

</div></b><!--EndFragment-->
</body>
</html>

# Purchase a Ticket
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Purchase a Ticket
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to purchase a ticket<br>College of Charleston: wants to receive money from the transaction and ensure an accurate inventory of tickets
Preconditions | The ticketing software is running and execution normally<br>The user has found whatever play being searched for and proceeded to checkout<br>There exists some ticket in the inventory that is able to be purchased
Success Guarantee | Transaction is recorded and performed accurately<br>The ticket is provided to the user without issue<br>Receipt is also created and distributed to the reader<br>Ticket inventory is updated accordingly
Main Success Scenario | 1. The user enters in their payment information<br>2. The user confirms the purchase<br>3. The transaction completes successfully and the ticket is digitally sent to the user<br>4. The system updates the ticket inventory to account for the purchased ticket
Extensions | 2a. The user attempts to purchase a ticket but there are no tickets available<br>* A warning will be displayed to the User that no tickets remain for this event<br>* They will be notified of any similar events on other days that have available tickets<br>3a. The transaction fails to complete<br>* An error will be displayed to the user and an admin will be alerted to the failure<br>* The ticket that was attempted to be purchased will be held in reserve for 24 hours or until an admin can resolve the error and allow the user to purchase the desired ticket<br>3b. The ticket is never sent<br>* An error message will be sent to both the User and an admin<br>* The system will allow the user to choose between receiving a full refund or waiting until an admin is able to resolve the issue and send them a ticket<br>4a. The ticket inventory is not updated/updated incorrectly<br>* The system will attempt to check for discrepancies in ticket inventory and alert an admin<br>* An admin with appropriate authority will enter the database manually and correct the ticket amounts<br>* The system will be reviewed to figure out what caused the discrepancy and how to fix it
Special Requirements | Java<br>Compatibility with different payment methods
Technology and Data Variations List | 3a. Payment system that can interface with different payment providers and securely complete transactions<br>4a. Database that can store ticket information
Frequency of Occurrence | Almost continuously
Miscellaneous | Should users be allowed to store payment information on their account so that it can be auto filled in the checkout screen?

</div></b><!--EndFragment-->
</body>
</html>

# Log Out
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Log Out
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to log out of their account
Preconditions | The ticketing software is running and executing normally<br>The user already has a valid account<br>The user is already logged into their account
Success Guarantee | The user is successfully logged out
Main Success Scenario | 1. The user navigates to the “settings” option<br>2. The user selects the “log out” option<br>3. The user confirms their selection and is logged out
Extensions | 3a. The user confirms their selection but, is not logged out<br>* The system will display an error to the user<br>* The user will be prompted to attempt logging out again
Special Requirements | Java<br>Settings screen<br>Log out functionality
Technology and Data Variations List | 
Frequency of Occurrence | Almost continuously
Miscellaneous | Will the "Log Out" button only be available within the settings page?

</div></b><!--EndFragment-->
</body>
</html>