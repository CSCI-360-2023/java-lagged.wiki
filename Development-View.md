These are the Operation Contracts that were used while developing this system.

# Creating an Account

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | createAccount()
--|--
Cross References | Use Case: Creating an Account
Prerequisites | An account can be created and stored in database
Post Requisites | The transaction is completed and recorded

</div></b><!--EndFragment-->
</body>



# Login

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logIn()
--|--
Cross References | Use Case: Login
Prerequisites | User has a valid account and is not already logged in
Post Requisites | The user has entered login information and is awaiting verification

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | verifyLogIn()
--|--
Cross References | Use Case: Login
Prerequisites | Login information has been input
Post Requisites | Login information is either confirmed or denied by the database

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logInAccess()
--|--
Cross References | Use Case: Login
Prerequisites | Login information has been checked by the database
Post Requisites | Login access is either granted or denied to the user

</div></b><!--EndFragment-->
</body>
</html>



# Search for a Play

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | searchPlay()
--|--
Cross References | Use Case: Search for a Play
Prerequisites | The user has navigated to the search bar and entered some criteria to search by
Post Requisites | Plays that match the criteria are displayed to the user

</div></b><!--EndFragment-->
</body>
</html>



# Purchase a Ticket

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | payment()
--|--
Cross References | Use Case: Purchase a Ticket
Prerequisites | The user has selected some event that they wish to purchase a ticket for
Post Requisites | Payment information is entered and ready to be processed

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | completeTransaction()
--|--
Cross References | Use Case: Purchase a Ticket
Prerequisites | The user has confirmed their purchase
Post Requisites | The transaction is completed and recorded

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | update()
--|--
Cross References | Use Case: Purchase a Ticket
Prerequisites | The transaction has been completed and recorded
Post Requisites | The ticket inventory has been updated with the new number of tickets

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirmation()
--|--
Cross References | Use Case: Purchase a Ticket
Prerequisites | Payment is pending and ready to be processed
Post Requisites | Payment is either confirmed or denied by the user

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | printReceipt()
--|--
Cross References | Use Case: Purchase a Ticket
Prerequisites | purchase has been completed
Post Requisites | A message is printed out to the console, giving the purchase date, buyer name, total cost, event name, and the names of the purchased tickets.

</div></b><!--EndFragment-->
</body>
</html>



# Log Out

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logOut()
--|--
Cross References | Use Case: Log Out
Prerequisites | User is logged in
Post Requisites | User confirms information

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirm()
--|--
Cross References | Use Case: Log Out
Prerequisites | User is logged in<br>Logging out is underway
Post Requisites | User is logged out

</div></b><!--EndFragment-->
</body>
</html>