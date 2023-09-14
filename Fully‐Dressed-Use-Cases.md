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
Preconditions | The ticketing software is running and executing normallyThere exists some play of a desired genre that has 4 congruous seats available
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