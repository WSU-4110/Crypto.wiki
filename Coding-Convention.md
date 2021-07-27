## Source Files Descriptions 

## **src**

|File Name|Description|
|---------|-----------|
|Index.js| Our main file.|
|App.js| Deals with routing, determines what happens when users visit pages.|
|Firebase.js| Where Firebase authorization is imported and creates and initialized a Firebase app instance by using the hidden environment variables. |



## **src/context**

|File Name|Description|
|---------|-----------|
|AuthContext.js| Context page for authentication. Allows us to share values between components without having to explicitly pass a prop though.  The context page contains multiple Firebase functions that deal with user registration, login and more. |


## **src/services**

|File Name|Description|
|---------|-----------|
|userClient.js| postUser request for back-end|



## **src/components**

|File Name|Description|
|---------|-----------|
|CryptoChart.js| Action for cryptocurrency charts|

 - CryptoChartHeader.js: Config for cryptocurrency charts

 - EmailSignup.js: Email signup for subscription service 

 - FirstPartyEducation.js: First-Party Education

 - ForgotPassword.js: Password Reset

 - FormatChart.js: Setup for cryptocurrency charts

 - Header.js: Navigation for website 

 - Help.js: FAQ page 

 - Login.js: User login 

 - Policy.js: Privacy Policy 

 - PrivateRoute.js: Route to lock down pages that users need to be singed in to access

 - Profile.js: User Profile

 - ProfileChange.js: Change user email and change user password 

 - Register.js: User registration 

 - Search.js: Cryptocurrency search 

 - SystemUpdates.js: Past and future system updates and bug fixes 

 - ThirdPartyEducation.js: Third-Party Education


