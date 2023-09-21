# Purchasing a Ticket

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | payment()
--|--
Cross References | Use Case: Purchasing a Ticket
Prerequisites | The user has selected some event that they wish to purchase a ticket for
Post Requisites | Payment information is entered and ready to be processed

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | completeTransaction()
--|--
Cross References | Use Case: Purchasing a Ticket
Prerequisites | The user has confirmed their purchase
Post Requisites | The transaction is completed and recorded

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | update()
--|--
Cross References | Use Case: Purchasing a Ticket
Prerequisites | The transaction has been completed and recorded
Post Requisites | The ticket inventory has been updated with the new number of tickets

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirmation()
--|--
Cross References | Use Case: Purchasing a Ticket
Prerequisites | Payment is pending and ready to be processed
Post Requisites | Payment is either confirmed or denied by the user

</div></b><!--EndFragment-->
</body>
</html>


# Log In

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logIn()
--|--
Cross References | Use Case: Logging In
Prerequisites | User has a valid account and is not already logged in
Post Requisites | The user has entered login information and is awaiting verification

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | verifyLogIn()
--|--
Cross References | Use Case: Logging In
Prerequisites | Login information has been input
Post Requisites | Login information is either confirmed or denied by the database

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logInAccess()
--|--
Cross References | Use Case: Logging In
Prerequisites | Login information has been checked by the database
Post Requisites | Login access is either granted or denied to the user

</div></b><!--EndFragment-->
</body>
</html>


# Creating an Account

# Search for a Play

# Sorting Plays

# Selecting Seats

#Logging Out

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logOut()
--|--
Cross References | Use Case: Logging Out
Prerequisites | User is logged in
Post Requisites | User confirms information

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirm()
--|--
Cross References | Use Case: Logging Out
Prerequisites | User is logged in<br>Logging out is underway
Post Requisites | User is logged out

</div></b><!--EndFragment-->
</body>
</html>


# Deleting Account

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | deleteAcct()
--|--
Cross References | Use Case: Deleting Account
Prerequisites | User is logged in
Post Requisites | User is prompted for login information

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | requestLogIn()
--|--
Cross References | Use Case: Deleting Account
Prerequisites | User is logged in<br>Deleting account is underway
Post Requisites | User is prompted for login information

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | logIn(usrnme: String, psswd: String)()
--|--
Cross References | Use Case: Deleting Account
Prerequisites | User is logged in<br>Deleting account is underway
Post Requisites | User confirms information

</div></b><!--EndFragment-->
</body>

<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirm()
--|--
Cross References | Use Case: Deleting Account
Prerequisites | User is logged in<br>Deleting account is underway
Post Requisites | Account is removed from database<br>User is no longer logged in

</div></b><!--EndFragment-->
</body>
</html>


# Submit a Bug Report

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | reportBug(desc: String)
--|--
Cross References | Use Case: Submit a Bug Report
Prerequisites | 
Post Requisites | Report is logged to the System<br>Report is sent to System Administrators

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | confirm()
--|--
Cross References | Use Case: Submit a Bug Report
Prerequisites | A bug was reported
Post Requisites | A confirmation message is returned

</div></b><!--EndFragment-->
</body>
</html>

# Selects a Calendar Event

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | selectEvent(event: Event)
--|--
Cross References | Use Case: Selects a Calendar Event
Prerequisites | Interactive event calendar is open
Post Requisites | Event selection is sent to system

</div></b><!--EndFragment-->
</body>


<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3fdc280c-7fff-7038-3186-45e5c70dd29d"><div dir="ltr" style="margin-left:0pt;" align="left">

Operation | eventDesc()
--|--
Cross References | Use Case: Selects a Calendar Event
Prerequisites | Interactive event calendar is open<br>User selects event
Post Requisites | Description page for event is opened

</div></b><!--EndFragment-->
</body>
</html>
