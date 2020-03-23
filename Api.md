It is now possible to connect with Cryptopus via an Api User.

This Api User is personalized and able to query all Accounts it is enabled in for either a name or a tag.

# Creating an Api User

1. Go to your Profile Page (click on your name to the top right).
2. Switch to the tab 'Api-Users'.
3. Press the button 'New'.

This new api user does not have any rights yet. You have to enable him for every Team you want him to have access to.

# Give rights to the api user

1. Go to the page of the team for which you want to enable the api user.
2. Switch to the tab 'Api-Users'.
3. Toggle 'Enabled'.

# Accessible Routes

Lock an ApiUser by id: 		/api/api_users/1/lock     (GET)
Unlock an Api User:    		/api/api_users/1/unlock   (GET)
Refresh Token: 	       		/api/api_users/1/lock 	 (GET)
To Delete a Token:     		/api/api_users/1/token    (DELETE)

Team Members:	       		/api/teams
Last Team Member Teams:		/api/teams/last_teammember_teams


# Authorization
You need to set the headers 
`Authorization-User: YOUR_API_USERNAME` 
`Authorization-Password: YOUR_TOKEN` 
in your request. <br>

**The Token has to be base64 encoded.**

# Api user
Besides manually clicking in the profile page, it is possible to access your api users via your usual username and password. But keep in mind, these ones are user specific! This requires you to set the same headers as above and enables you to connect to 

/api/api_users           -> retrive all API users<br>
/api/api_users/:id       -> get an API user by ID<br>
/api/api_users/:id/token -> refresh the Token of an API user<br>

# Account
Accounts can be updated through the Api. Therefore you need to be in the Team in which the account belongs to and you need to know the :id of the account.<br>

**Avoid giving the Query in the URL** like this:<br>
PATCH /api/accounts/:id?QUERY<br>


**If you prefer sending the data in the JSON format, follow these steps:**
1. Add the required headers to the cURL as follows:<br>
--header 'Accept: application/json' <br>
--header 'Content-Type: application/json'

2. Change the format that it matches the JSON 
In addition to this, you are ready to send a Request in the JSON format. 
The cURL for a PATCH request could look like this:<br>
curl --request PATCH 'localhost:3000/api/accounts/1' --header 'Authorization-User: YOUR_AUTH_USER' --header 'Authorization-Password: YOUR_AUTH_PASSWORD_BASE64_ENCODED' --header 'Accept: application/json' --header 'Content-Type: application/json' --data '{"account": {"accountname": "Bob Meyer"}}'


Basic cURL request from Command line:
curl -X PATCH -d "account%5Btag%5D=taggy&account%5Baccountname%5D=Bob+Meyer" --header 'Authorization-Password: YOUR_AUTH_PASSWORD_BASE64_ENCODED' --header 'Authorization-User: YOUR_AUTH_USER' --url 'http://localhost:3000/api/accounts/1'

The QUERY needs to look similar this:<br>
e.g. account%5Baccountname%5D=Bob+Meyer&account%5Btag%5D=taggy<br>

In the Background is equal to this:<br>

   {"account"=>{"accountname"=>"Bob Meyer",      "tag"=>"taggy"}} <br>

# Query Cryptopus with the api user

The api user can connect to the following endpoint: /api/accounts
Options are:

1. /api/accounts?q=QUERY
2. /api/accounts?tag=TAG

We recommend to use Postman to test the requests. 

Nevertheless, in case you want to work with curl, you can find examples here:

### Requests using cURL

This in an Example for an update call:
curl --request PATCH --url 'http://localhost:3000/api/accounts/1' 
--header 'Authorization-Password: YOUR_AUTH_PASSWORD_BASE64_ENCODED' 
--header 'Authorization-User: YOUR_AUTH_USER'
--data 'account%5Btag%5D=taggy&account%5Baccountname%5D=Bob+Meyer'

Use this for a GET:
curl --request GET --url 'http://localhost:3000/api/accounts/1' 
--header 'Authorization-Password: YOUR_AUTH_PASSWORD_BASE64_ENCODED' 
--header 'Authorization-User: YOUR_AUTH_USER'

Keep in mind that your you'll find the Auth credentials on your name tab, in the Application.

If you don't give any option, Cryptopus will return all Accounts the api user has permission to.

# Api users token renewal

With /api/api_users/:id/token, you renew an api user. <br>

A renewal will mean, that the api user will now again be valid for a certain timespan (see on your profile page)
Additionally, if he was locked, the renewal will unlock him again.
Finally, the response contains the new token of the api user, which you need to store.