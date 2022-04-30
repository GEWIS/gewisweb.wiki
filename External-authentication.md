Authentication API
==================
The authentication API for the GEWIS website uses [JWT](https://jwt.io/) tokens and it's usage is described below.

Token
-----
Tokens are [JWT](https://jwt.io/) tokens. They are signed with the app secret. They always have the type `HS512`.

Tokens have the following contents:

- `lidnr` of the GEWIS Member
- Expiration time in UTC (tokens are valid for 5 minutes)
- Creation time in UTC
- Nonce

Based on additional needs by the external application, the following claims can be added:

- `email` => e-mail address
- `family_name` => given surname or last name
- `given_name` => given name or first name
- `is_18_plus` => whether or not the member is 18+
- `membership_type` => type of membership
- `middle_name` => middle name

However, the usage of these claims has to be motivated to and subsequently approved by the GEWIS privacy responsible.

Apps
----
An app has the following properties:

- Name (just for identification)
- appId (public)
- secret (shared between app and the GEWIS Website)
- callback (URL to be called after authentication)
- url (URL to the homepage of the application)

The callback and url are required to be hosted on a website that supports SSL/TLS (URL starts with `https`).

Basic flow
----------

- User requests login from the app
- App redirects to `https://gewis.nl/token/{appId}`
- User logs in on the GEWIS website if needed
- On first authentication the user should authorise the app / if the user has not used the app they will be reminded
- If the user authorises the app, the GEWIS website redirects to `{callback}?token={token}`
- The app verifies the token

**Alternative:**
- If the user does not authorise the app, the GEWIS website redirects to `{url}` (i.e., the homepage of the app)

See also the sequence diagram below:

![GEWIS website app authentication](https://user-images.githubusercontent.com/4983571/166095547-90a7b2ed-6dcb-4315-987a-ee939f6b4de1.svg)


<!--- ![App authentication](https://raw.githubusercontent.com/wiki/GEWIS/gewisweb/img/gewisweb-app-auth.png) --->
<!---
title GEWIS website app authentication

User->App: Authentication request
App->User: Redirect to gewisweb for token
User->GEWIS website: Request token

opt User is not logged in
    GEWIS website->User: Login form
    User->GEWIS website: Credentials
    GEWIS website->GEWIS website: Verify credentials
end

alt First time authenticating 
	GEWIS website->User: Authorisation prompt
	
    alt User confirms
    	GEWIS website->User: Callback URL with token
		User->App: Visit callback URL
    else User denies
    	GEWIS website->User: URL to homepage of app
		User->App: Visit URL
    end

else > 90 days since last authentication
	GEWIS website->User: Authorisation reminder
    User->GEWIS website: Confirms
    GEWIS website->User: Callback URL with token
	User->App: Visit callback URL
else
	GEWIS website->User: Callback URL with token
	User->App: Visit callback URL
end
-->

Verifying a token
-----------------
To verify the token, the following needs to be verified:

- The HMAC of the token (most JWT libraries should do this automatically, but verify this)
- Expiration time of the token (it shouldn't be expired)