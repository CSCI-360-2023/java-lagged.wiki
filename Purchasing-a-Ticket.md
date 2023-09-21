<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-38a5773a-7fff-00ec-bd1c-d51f332ddedf"><div dir="ltr" style="margin-left:0pt;" align="left">

Use Case Section | Comment
-- | --
Use Case Name | Purchasing a ticket
Scope | Java-lagged team designed event ticketing software
Level | User Goal
Primary Actor | User
Stakeholders and Interests | User: wants to purchase a ticketCollege of Charleston: wants to receive money from the transaction and ensure an accurate inventory of tickets
Preconditions | The ticketing software is running and executing normallyThe user has found whatever play being searched for and proceeded to checkoutThere exists some ticket in the inventory that is able to be purchased
Success Guarantee | Transaction is recorded and performed accuratelyThe ticket is provided to the user without issueReceipt is also created and distributed to the readerTicket inventory is updated accordingly
Main Success Scenario | The user enters in their payment informationThe user confirms the purchaseThe transaction completes successfully and the ticket is digitally sent to the userThe system updates the ticket inventory to account for the purchased ticket
Extensions | 2a. The user attempts to purchase a ticket but there are no tickets availableA warning will be displayed to the User that no tickets remain for this eventThey will be notified of any similar events on other days that have available tickets3a. The transaction fails to completeAn error will be displayed to the user and an admin will be alerted to the failureThe ticket that was attempted to be purchased will be held in reserve for 24 hours or until an admin can resolve the error and allow the user to purchase the desired ticket3b. The ticket is never sentAn error message will be sent to both the User and an adminThe system will allow the user to choose between receiving a full refund or waiting until an admin is able to resolve the issue and send them a ticket4a. The ticket inventory is not updated/updated incorrectlyThe system will attempt to check for discrepancies in ticket inventory and alert an adminAn admin with appropriate authority will enter the database manually and correct the ticket amountsThe system will be reviewed to figure out what caused the discrepancy and how to fix it
Special Requirements | JavaCompatibility with different payment methods
Technology and Data Variations List | 3a. Payment system that can interface with different payment providers and securely complete transactions4a. Database that can store ticket information
Frequency of Occurrence | Almost continuously
Miscellaneous | Should users be allowed to store payment information on their account so that it can be autofilled in the checkout screen?

</div><br /></b><!--EndFragment-->
</body>
</html>