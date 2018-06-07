It is now possible to connect with Cryptopus via an Api User.

This Api User is personalized and able to query all Accounts it is enabled in for either a name or a tag.

## Creating an Api User

1. Go to your Profile Page (click on your name to the top right).
2. Switch to the tab 'Api-Users'.
3. Press the button 'New'.

This new api user does not have any rights yet. You have to enable him for every Team you want him to have access to.

## Give rights to the api user

1. Go to the page of the team for which you want to enable the api user.
2. Switch to the tab 'Api-Users'.
3. Toggle 'Enabled'.

## Query Cryptopus with the api user

You need to set the headers 
`Authorization-User: YOUR_API_USERNAME` 
`Authorization-Password: YOUR_TOKEN` 
in your request. The Token has to be base64 encoded.

The api user can connect to the following endpoint: /api/accounts
Options are:

1. /api/accounts?q=QUERY
2. /api/accounts?tag=TAG

If you don't give any option, Cryptopus will return all Accounts the api user has permission to.

## Accessing your api users

Besides manually clicking in the profile page, it is possible to access your api users via your usual username and password. This requires you to set the same headers as above and enables you to connect to 

/api/api_users
/api/api_users/:id/token

With /api/api_users, you receive all your api users. 

With /api/api_users/:id/token, you renew an api user.
A renewal will mean, that the api user will now again be valid for a certain timespan (see on your profile page)
Additionally, if he was locked, the renewal will unlock him again.
Finally, the response contains the new token of the api user, which you need to store.