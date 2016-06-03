# Fabricator

There are four fabricator to generate a team, group, account or user.
All Attributes are generated randomly.

## Account

To create an account:
`Fabricate(:account)`

## Group
To create a group:
`Fabricate(:group)`

## Teams

Teams can be 'private' or 'non_private'

To create a non_private_team:
`Fabricate(:non_private_team)`

To create a private_team:
`Fabricate(:private_team)`

Creating a team creates a group and an account or it aswell. Additionaly it fabricates a User as it's creator and, for non_private Teams, adds every available admin to the list of teammembers.

## Groups

To create a group:
`Fabricate(:group)`

##Users

A created User can be a simple 'user' or an 'admin'

To create a user:
`Fabricate(:user)`

To create an admin:
`Fabricate(:admin)`

Admins will be added to every non_private team as a member in the fabrication Process.


