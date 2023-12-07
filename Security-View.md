# Brute Force Attack

In this scenario, we’re creating a way to prevent a malicious actor from using brute force algorithms or online password dictionaries to forcefully guess a user’s password. This is done by adding a verification system to the login operation, as well as setting a limit to how many times logging in may be attempted.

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

# Stolen Log in information

In this scenario, there is a malicious actor that has obtained a user’s password and is attempting to gain access to their account to steal sensitive information. For this, we’ve implemented a 2-factor authentication verification.

## SSD
![Abuse Use Case - Stolen Login drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/37f0f624-4cc6-45fb-b2a1-364a617de4ea)

## Operation Contracts
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1c831212-7fff-bd72-2845-00c92cc7eb0e"><div dir="ltr" style="margin-left:0pt;" align="center">

Operation | begin2FA()
-- | --
Cross-Reference | Stolen Login Information
Precondition | Login info has been successfully verified
Postcondition | A 2FA code is generated and emailed to the user

</div><br /></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3747f2a0-7fff-e0cb-9d65-1b120d758968"><div dir="ltr" style="margin-left:0pt;" align="center">

Operation | verify2FA()
-- | --
Cross-Reference | Stolen Login Information
Precondition | 2FA code has been received by the user and input into the system
Postcondition | 2FA is verified as valid or invalid

</div><br /></b><!--EndFragment-->
</body>
</html>

## Domain Model
![Abuse Use Case Domain Model- Stolen Login drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/58e40b5e-0033-47dc-98ee-0f09cea73176)

## UML Diagram
![Abuse Use Case UML Diagram- Stolen Login drawio](https://github.com/CSCI-360-2023/java-lagged/assets/143139448/e3f908d7-66da-4695-a729-eac222fa43d2)

# Security Paper
![image](https://github.com/CSCI-360-2023/java-lagged/assets/143139418/8ef26fa9-b36c-4c85-9601-811f325a84cb)
![image](https://github.com/CSCI-360-2023/java-lagged/assets/143139418/0e6ad382-17a1-4a00-a4b6-929ea9730bed)

