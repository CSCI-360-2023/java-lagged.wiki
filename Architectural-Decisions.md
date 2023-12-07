The goal of this project is to create a java app secure ticketing system for the College of Charleston that can interact with a database and allow users to search for events and purchase tickets for those events if available. Additionally, the project will contain a mock process payment and a display message of payment success as well as updating the ticket inventory after a transaction. The project will allow users to securely login to their own profiles using a unique username and a password that must be 15 characters and include a lowercase letter, upper case letter, number, and special character. If possible to implement, the project will also add purchased tickets, event date/time and info to the user's Google Calendar and allow users to choose their seats in a seated event.

Questions: 
1.How many events would this program be expected to track?

2.Should user profiles contain any other information, such as age?

3.Can we assume that only CofC students and/or faculty will be using this application?

4.We could implement a sorting filter to user queries to help them find events faster (i.e. 5.sort by time/location of event)

6.Should we allow one user to purchase more than one ticket?

Intro
 We will specify all additional requirements for our ticketing system in this document

Errors
 Categorize all errors and logs them in a database to be review for consistent problems

Security
 You will need 2 factor authentication from a 3rd party app authenticator to sign up for an account, or you will be charged as a guest with no information saved

Usability
 All prices will be listed pre tax clearly before purchase, and all fees and other small rules will be listed in bold with different languages, like a no refund policy

Performance
 Option for guest check out

Providers
 Will need to be able to interact with multiple different providers, like PayPal and other 3rd party online payments.

OTHER
 Will need to take data from the college about location and the seating arrangements to accurately display the positions of each seat.


 Will need to be able to use the colleges’ student verification system to verify student pricing.