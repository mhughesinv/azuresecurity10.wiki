# Quick guide for enabling MFA for administrative users

In this tutorial, learn how to quickly setup MFA for admin accounts. If you have not done this before then it would be recommended to perform this on a test user or have a secondary admin account should you lock yourself out.

## Exercise

1. Open up **Azure Active Directory**


![](https://github.com/mhughesinv/azuresecurity10/blob/master/ig/azuremennu.png)


2. Enter the **Users** section within **Manage**


3. Find the **Multi-Factor Authentication** button across the top

![](https://github.com/mhughesinv/azuresecurity10/blob/master/ig/MFA.PNG)


4. In the page that opens, you will see two settings for **Users** and **Service Settings**

![](https://github.com/mhughesinv/azuresecurity10/blob/master/ig/MFAMENU.PNG)


5. Enter the **Service Settings** menu and select the authentication methods in which you would prefer to use for MFA. You should have the option for the following
* Call to phone
* Test message to phone
* Notification through app
* Verification code from mobile app or hardware token


6. Select the users that would need the policy assigning to
* Select **enable**


7. Upon logging in as that user, you will be requested to complete the MFA setup such as entering your mobile phone number for SMS or creating a code through an app.