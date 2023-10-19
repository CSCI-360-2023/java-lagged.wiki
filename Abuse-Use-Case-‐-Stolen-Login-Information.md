A Malicious Actor has obtained a user’s password and is attempting to gain access to their account and steal sensitive information.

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
