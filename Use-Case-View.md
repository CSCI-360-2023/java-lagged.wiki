# Case 1
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-770423b9-7fff-96c2-01b5-b6b9f7378f3c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Purchasing a ticket for a play on 10/4/23.
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to purchase a ticket for a play on a specific date<br>College of Charleston: wants to receive money from the transaction and ensure an accurate inventory of tickets
Preconditions | The ticketing software is running and executing normally<br>There exists some ticket in the inventory that is able to be purchased for a play on the desired date
Success Guarantee | Transaction is recorded and performed accurately<br>The ticket is provided to the user without issue<br>Receipt is also created and distributed to the reader<br>Ticket inventory is updated accordingly
Main Success Scenario | User logs in to the event ticketing system<br>User navigates to the search bar to input the name of the event<br>The search bar returns the event that the user is looking for<br>The user purchases a ticket for the event<br>The user proceeds to checkout where payment method can be specified and the transaction can be recorded<br>The transaction completes successfully and the ticket is digitally sent to the user<br>The system updates the ticket inventory to account for the purchased ticket
Extensions | 1a. The user attempts to login with incorrect login information<br>&emsp;An error is reported to the user<br>&emsp;The user is allowed to try and input their login information up to 5 times<br>&emsp;If 5 attempts are exceeded, the user will be directed to reset their login information<br>3a. The search bar does not find the desired event<br>&emsp;The system will report that 0 results were found from the user’s query<br>&emsp;A pop-up will notify the user to try using the filter feature to try and search for events on a specific day to find their event<br>&emsp;&emsp;This is useful since the User may have unintentionally misspelled the event name, which caused the system to be unable to &emsp;&emsp;find it by name alone<br>4a. The user attempts to purchase a ticket but there are no tickets available<br>&emsp;A warning will be displayed to the User that no tickets remain for this event<br>&emsp;They will be notified of any similar events on other days that have available tickets<br>6a. The transaction fails to complete<br>&emsp;An error will be displayed to the user and an admin will be alerted to the failure<br>&emsp;The ticket that was attempted to be purchased will be held in reserve for 24 hours or until an admin can resolve the error and allow the user to purchase the desired ticket<br>6b. The ticket is never sent<br>&emsp;An error message will be sent to both the User and an admin<br>&emsp;The system will allow the user to choose between receiving a full refund or waiting until an admin is able to resolve the issue and send them a ticket<br>7a. The ticket inventory is not updated/updated incorrectly<br>&emsp;The system will attempt to check for discrepancies in ticket inventory and alert an admin<br>&emsp;An admin with appropriate authority will enter the database manually and correct the ticket amounts<br>&emsp;The system will be reviewed to figure out what caused the discrepancy and how to fix it
Special Requirements | Java<br>Two-Factor Authentication<br>Guest Checkout Feature<br>Compatibility with different payment methods
Technology and Data Variations List | *a. Certain individuals must have admin authority to access the ticket database and resolve any errors that might occur in the system<br>3a. Search bar that can quickly and accurately find an event based on its name<br>3b. A search filter that would allow users to specifically search for events of a certain genre or taking place on a certain day or within a certain time span.<br>5a. A payment system that will allow users to pay using credit card or Cougar Cash<br>6a. User’s email address so that tickets can be sent to them<br>7a. A database where information about tickets can be stored and updated
Frequency of Occurrence | Almost continuously
Miscellaneous | How do we ensure that the system will be able to detect discrepancies in the ticket inventory if a discrepancy occurs?<br>If we factor tax into the ticket payment, how do we account for tax law variations?

</div></b><!--EndFragment-->
</body>
</html>

# Case 2
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9c0ed267-7fff-5fd4-938c-dc5710f52d37"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Searching for a play of a certain genre that has 4 open seats right next to each other.
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to search for a play of a certain genre that has 4 congruous seats
Preconditions | The ticketing software is running and executing normally<br>There exists some play of a desired genre that has 4 congruous seats available
Success Guarantee | The search filter functions efficiently and accurately without error<br>The database accurately returns data about the event being searched for
Main Success Scenario | The user logs into the Event Ticketing System<br>The user navigates to the search bar filter function<br>The user filters all available plays for those that are of a certain genre (i.e. Comedy, Tragedy, etc.)<br>The user further filters these results to find those plays that have 4 congruous seats<br>All plays matching both criteria are accurately displayed to the user
Extensions | 1a. The user attempts to login with incorrect login information<br>&emsp;An error is reported to the user<br>&emsp;The user is allowed to try and input their login information up to 5 times<br>&emsp;If 5 attempts are exceeded, the user will be directed to reset their login information<br>5a. No plays are found that match both criteria<br>&emsp;The system will report that 0 results were found from the user’s query<br>&emsp;The user will be advised to alter their search filters in order to find other events, since the ones the user desires are unavailable
Special Requirements | Java<br>Two-Factor Authentication<br>Guest Checkout Feature
Technology and Data Variations List | *a. Certain individuals must have admin authority to access the ticket database and resolve any errors that might occur in the system<br>2a. A search filter that would allow users to specifically search for events of a certain genre or having a certain number of congruous seats<br>5a. A system message that will alert the user if no plays match their desired query
Frequency of Occurrence | Practically continuously
Miscellaneous | Would users be allowed to specify seat location in addition to congruity? I.e. would users be able to search for plays with 4 congruous seats in the front row?<br>What would be the default method for displaying events? I.e. would they be displayed alphabetically or chronologically or in a calendar format?<br>What other filters are available to the user?

</div></b><!--EndFragment-->
</body>
</html>

# Purchasing a Ticket
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-38a5773a-7fff-00ec-bd1c-d51f332ddedf"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Purchasing a ticket
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to purchase a ticket<br>College of Charleston: wants to receive money from the transaction and ensure an accurate inventory of tickets
Preconditions | The ticketing software is running and executing normally<br>The user has found whatever play being searched for and proceeded to checkout<br>There exists some ticket in the inventory that is able to be purchased
Success Guarantee | Transaction is recorded and performed accurately<br>The ticket is provided to the user without issue<br>Receipt is also created and distributed to the reader<br>Ticket inventory is updated accordingly
Main Success Scenario | The user enters in their payment information<br>The user confirms the purchase<br>The transaction completes successfully and the ticket is digitally sent to the user<br>The system updates the ticket inventory to account for the purchased ticket
Extensions | 2a. The user attempts to purchase a ticket but there are no tickets available<br>&emsp;A warning will be displayed to the User that no tickets remain for this event<br>&emsp;They will be notified of any similar events on other days that have available tickets<br>3a. The transaction fails to complete<br>&emsp;An error will be displayed to the user and an admin will be alerted to the failure<br>&emsp;The ticket that was attempted to be purchased will be held in reserve for 24 hours or until an admin can resolve the error and allow the user to purchase the desired ticket<br>3b. The ticket is never sent<br>&emsp;An error message will be sent to both the User and an admin<br>&emsp;The system will allow the user to choose between receiving a full refund or waiting until an admin is able to resolve the issue and send them a ticket<br>4a. The ticket inventory is not updated/updated incorrectly<br>&emsp;The system will attempt to check for discrepancies in ticket inventory and alert an admin<br>&emsp;An admin with appropriate authority will enter the database manually and correct the ticket amounts<br>&emsp;The system will be reviewed to figure out what caused the discrepancy and how to fix it
Special Requirements | Java<br>Compatibility with different payment methods
Technology and Data Variations List | 3a. Payment system that can interface with different payment providers and securely complete transactions<br>4a. Database that can store ticket information
Frequency of Occurrence | Almost continuously
Miscellaneous | Should users be allowed to store payment information on their account so that it can be autofilled in the checkout screen?

</div><br /></b><!--EndFragment-->
</body>
</html>

# Log In
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Log in
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to log into their account
Preconditions | The ticketing software is running and executing normally<br>The user already possesses a valid account
Success Guarantee | The User enters their login information accurately<br>The system successfully validates the login information and grants  the user access to their account
Main Success Scenario | User navigates to the login button<br>On the login screen, the user enters their username and password<br>The system checks the username and password and recognizes them as valid<br>The user is granted access to their account
Extensions | 2a. The user attempts to login with incorrect login information<br>&emsp;An error is reported to the user<br>&emsp;The user is allowed to try and input their login information up to 5 times<br>&emsp;If 5 attempts are exceeded, the user will be directed to reset their login information<br>3a. The system fails to recognize the username and password as valid (even though they are)<br>&emsp;An error is reported to the user<br>&emsp;The user will be prompted to re-enter their login information<br>&emsp;If the error persists, the user will be directed to reset their login information or submit a bug report to the system<br>4a. The user is not granted access to their account<br>&emsp;The system will log the error and direct the user to try and login again<br>&emsp;Repeated failed attempts will signal the System to contact the Administrators about the error
Special Requirements | Java
Technology and Data Variations List | 2a. A database that can be used to store and verify login information
Frequency of Occurrence | Almost continuously
Miscellaneous | Will login need to use the same two-factor authentication as creating an account?

</div></b><!--EndFragment-->
</body>
</html>

# Creating an Account
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7fe336f2-7fff-c0fe-9111-8528a3685d5f"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Creating an account
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to create an account to use this software<br>College of Charleston: wants to track the number of people using this software
Preconditions | The ticketing software is running and executing normally<br>There is space in the database to store the login information of another account
Success Guarantee | A new account is successfully created
Main Success Scenario | User navigates to the “Create Account” button<br>User enters a valid username and password that has at least one Uppercase, one lowercase, a number, special character, and a minimum of 10 characters<br>The user will be prompted to verify their identity through a 3rd-party authenticator<br>The system creates a new account and automatically logs the user into it
Extensions | 2a. The user enters an invalid username or password<br>&emsp;The user will be informed that their username/password is invalid and prompted to enter a new one<br>3a. Two-factor authentication fails to validate the identity of the user<br>&emsp;The system will display an error to the user<br>&emsp;The user will be prompted to reattempt two-factor authentification<br>4a. The system fails to create a new account<br>&emsp;An error will be reported to the user and to the System Administrators<br>&emsp;The user will be directed to try creating another account
Special Requirements | Java<br>Two-Factor Authentication
Technology and Data Variations List | 2a. A password verifier that will ensure all password meet the minimum password requirements<br>3a. A 3rd-party authenticator app that can be used for two-factor authentication<br>4a. Database that can store account information for users
Frequency of Occurrence | Almost continuously
Miscellaneous | What application should be used to facilitate two-factor authentication?

</div></b><!--EndFragment-->
</body>
</html>

# Search for a Play
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-b3e4c650-7fff-1e46-2ac1-43109c8b5802"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Search for a play
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to find a specific play<br>College of Charleston: wants to sell tickets for that specific play
Preconditions | The ticketing software is running and executing normally<br>There exists some play in the System that the user wants to find
Success Guarantee | The user’s desired play is successfully found
Main Success Scenario | The user navigates to the search bar<br>The user searches for the desired play using some criteria (i.e. name, date, etc.)The system returns the correct play that the user desired
Extensions | 3a. The system fails to return the correct play that the user desired<br>&emsp;The system will report to the user that 0 results were found for their query<br>&emsp;The user will be prompted to attempt a new query or else search for a new play entirely
Special Requirements | Java
Technology and Data Variations List | 1a. A search bar where the user can enter in some criteria and have the database return all plays matching that criteria
Frequency of Occurrence | Almost continuously
Miscellaneous | How should the returned plays be sorted and displayed to the user?<br>How many plays should be displayed to the user at once?

</div></b><!--EndFragment-->
</body>
</html>

# Sorting Plays
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-260d280b-7fff-5a62-f644-0d77462c431c"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Sorting Plays
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to sort existing plays based on some criteria (i.e. alphabetically, chronologically, etc.)
Preconditions | The ticketing software is running and executing normally<br>Existing plays are able to be sorted
Success Guarantee | Existing plays are sorted based on User criteria<br>The sorted plays are displayed to the user
Main Success Scenario | The user selects “Advanced Filter”<br>The user chooses an option to sort by (Alphabetical, Chronological, within a certain period of time)The plays are sorted and displayed to the user
Extensions | 3a. The plays are sorted incorrectly<br>&emsp;The user will have the ability to submit a bug report indicating that the sorting feature is incorrect
Special Requirements | JavaA Sorting Algorithm
Technology and Data Variations List | 2a. A sorting algorithm that can efficiently and accurately sort the events in the database and then display them to the user
Frequency of Occurrence | Almost continuously
Miscellaneous | What specific sorting algorithm should be used?<br>Would different sorting algorithms be needed based on what criteria the user wishes to sort by?

</div></b><!--EndFragment-->
</body>
</html>

# Selecting Seats
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-66fad4c3-7fff-86ec-fe7a-de30c55a864d"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Selecting Seats
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to select a specific seat or seats for their chosen play
Preconditions | The ticketing software is running and executing normally<br>There exists some seats available to be chosen by the user<br>The user has already selected a play
Success Guarantee | The system accurately records the seat(s) chosen by the user
Main Success Scenario | The user navigates to the seat selection screen before they purchase their ticket<br>The user selects a vacant seat or seats that they wish to reserve<br>The user confirms their selection and proceeds to checkout
Extensions | 2a. The user selects a non-vacant seat<br>&emsp;The user will be notified that the seat that have selected is already reserved<br>&emsp;They will be directed to select another seat
Special Requirements | Java<br>Seat selection screen
Technology and Data Variations List | 1a. A separate screen where users can see a map of the auditorium as well as what seats are available and which are already reserved before clicking whichever seat they would like to reserve<br>3a. A checkout page where the user can finalize their purchase after selecting a seat
Frequency of Occurrence | Almost continuously
Miscellaneous | What colors should be used to represent seats that are reserved versus those that are still available?<br>When purchasing a ticket, should the user always be taken to the Seat Selection Screen, or only if they choose to specify a seat?

</div></b><!--EndFragment-->
</body>
</html>

# Logging Out
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d003d908-7fff-e8ae-943f-21307f112ba1"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Logging out
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to log out of their account
Preconditions | The ticketing software is running and executing normally<br>The user already has a valid account<br>The user is already logged into their account
Success Guarantee | The user is successfully logged out
Main Success Scenario | The user navigates to the “settings” option<br>The user selects the “log out” option<br>The user confirms their selection and is logged out
Extensions | 3a. The user confirms their selection but, is not logged out<br>&emsp;The system will display an error to the user<br>&emsp;The user will be prompted to attempt logging out again<br>&emsp;The user will be given the option to submit a bug report to the Administrators
Special Requirements | Java<br>Settings screen<br>Log out functionality
Technology and Data Variations List | 1a. A page containing various miscellaneous settings for the user
Frequency of Occurrence | Almost continuously
Miscellaneous | Will the “Log Out” button only be available within the settings page?

</div></b><!--EndFragment-->
</body>
</html>

# Deleting Account
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1ed5292c-7fff-36d8-2336-936529f03b1f"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Deleting account
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to delete their account
Preconditions | The ticketing software is running and executing normally<br>The user has already registered a valid account with the system
Success Guarantee | The user’s account is successfully deleted and removed from the system database
Main Success Scenario | The user navigates to the “settings” option<br>The user selects “Delete Account”<br>The user re-enters their login information to confirm their identity<br>The user confirms their decision<br>The account is deleted and removed from the database
Extensions | 3a. The user attempts to login with incorrect login information<br>&emsp;An error is reported to the user<br>&emsp;The user is allowed to try and input their login information up to 5 times<br>&emsp;If 5 attempts are exceeded, the user will be directed to reset their login information<br>5a. The account is not deleted and/or removed from the database<br>&emsp;An error will be reported to the system administrators<br>&emsp;An admin will need to enter the database and manually correct the error
Special Requirements | Java<br>Account deletion functionality
Technology and Data Variations List | 1a. A page containing various miscellaneous settings for the user<br>5a. A database which stores account information that can be edited to remove deleted accounts
Frequency of Occurrence | infrequently
Miscellaneous | Should the user be required to complete two-factor authentication as well before they can delete their account?

</div></b><!--EndFragment-->
</body>
</html>

# Submit a Bug Report
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d31bc743-7fff-870c-2e26-82305b7b4b74"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Submit a bug report
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to submit a bug report to the System Administrators<br>College of Charleston: wants to be made aware of any issues to fix them as soon as possible
Preconditions | The ticketing software is running and executing normally<br>The user has some error that they wish to report
Success Guarantee | The user successfully writes a bug report<br>The report is successfully logged and sent to the system administrators
Main Success Scenario | The user navigates to the “Contact Us” section and opts to submit a bug report<br>The user is prompted to write a report with a maximum of 500 words, describing the error<br>The report is logged by the system and sent to the System Administrators
Extensions | 2a. The user attempts to write a report longer than 500 words<br>&emsp;The user will be notified that their report is too long<br>&emsp;The user will be advised to try and explain their error in more concise detail<br>3a. The report is not logged or sent to the System Administrators<br>&emsp;An error will be reported to the user<br>&emsp;The report will attempt to be resent
Special Requirements | Java<br>Bug reporting functionality
Technology and Data Variations List | 1a. A page containing various miscellaneous settings for the user<br>2a. A Bug Reporting feature that would allow the user to write and submit a report of an error<br>3a. Database that can store these reports to be fixed by the System Administrators
Frequency of Occurrence | Rarely
Miscellaneous | Should the maximum word count be altered?<br>Would the “Contact Us” feature only be found under settings?

</div></b><!--EndFragment-->
</body>
</html>

# Selects a Calendar Event
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ef10c2e0-7fff-d202-dc3b-a49b7fd51881"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Selects a calendar event
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to use the interactive calendar to select an event
Preconditions | The ticketing software is running and executing normally<br>There exists some events on the interactive calendar that can be selected
Success Guarantee | The user selects an event on the interactive calendar<br>The user is given information on the selected event
Main Success Scenario | The user navigates to the event calendar<br>The user selects an event on the calendar<br>The user is taken to the description page for that event
Extensions | 2a. The user is unable to select an event in the calendar<br>&emsp;The user will have the ability to submit a bug report about this issue<br>&emsp;The System Administrators will be notified of the error and rectify it<br>3a. The user is not taken to the description page for the event<br>&emsp;An error will be reported to the user<br>&emsp;The user will be prompted to try re-selecting the event or selecting a different event
Special Requirements | Java<br>Interactive Calendar
Technology and Data Variations List | 2a. An interactive Calendar that displays events on a calendar depending on when they occur<br>3a. An event description page that provides information about the page as well as an option to select seats and purchase a ticket
Frequency of Occurrence | Often
Miscellaneous | How many months in advance should the Calendar display events?

</div></b><!--EndFragment-->
</body>
</html>
