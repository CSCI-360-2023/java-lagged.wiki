# Brute Force

A Malicious Actor uses brute force algorithms or online password dictionaries in an attempt to forcefully guess a user’s password.

## SSD

![Abuse Use Case - Brute Force Attack drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/35f35c72-cbc4-46f2-aea4-6b91d4a86213)

## Operation Contracts

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c9df6877-7fff-3300-35ad-faf29cb61b97"><div dir="ltr" style="margin-left:0pt;" align="center">

Operation | loginAccess()
-- | --
Cross-Reference | Brute Force/Dictionary Attack
Precondition | User login info has been verified as either valid or invalid
Postcondition | User is granted or denied access to the account, if denied, the number of failed login attempts is incremented

</div><br /></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8dd27570-7fff-77fb-0a3e-2e3b3df97bdc"><div dir="ltr" style="margin-left:0pt;" align="center">

Operation | lockAccount()
-- | --
Cross-Reference | Brute Force/Dictionary Attack
Precondition | A fifth login attempt has failed
Postcondition | All further attempts are temporarily blocked

</div><br /></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-074d9d37-7fff-95d0-066d-8fe203af6cc6"><div dir="ltr" style="margin-left:0pt;" align="center">

Operation | alertUser()
-- | --
Cross-Reference | Brute Force/Dictionary Attack
Precondition | User account has been locked
Postcondition | An email is sent to the user informing them that their account has been locked

</div><br /></b><!--EndFragment-->
</body>
</html>

## Domain Model
![Abuse Use Case Domain Model- Brute Force Attack drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/75e0cb75-6c7f-4d9c-b537-1b4f90cb0ee9)

## UML Diagram
![Abuse Use Case UML Diagram- Brute Force Attack drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/2b35c88d-f020-41bd-8927-bb442db1ff21)

