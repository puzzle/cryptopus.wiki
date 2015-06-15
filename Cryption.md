#Caption

![Caption](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/caption.png)

| Name | Description |
|:------------|:-----------------|
|private_key encrypted|Private RSA key encrypted with user's password|
|private_key|Unencrypted private RSA key to decrypt team passwords|
|public_key|Public RSA key to encrypt team passwords|
|Plain-text password|Password as plain-text|
|Encrypted password|Password encrypted with public RSA key|


# Create new User

![Create New User work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_create_user.png)

1. A new RSA key pair is generated
2. RSA private key is encrypted with user's password
3. RSA key pair saved as User attributes


# User Bob creates new Team

![Create New Team work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_create_team.png)

1. Random team-password is created
2. Team-password is encrypted with Bob's public key
3. Encrypted password saved as Teammember attribute


# User Bob adds Alice to Team

![Add user to team work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_add_user_to_team.png)

1. Encrypted password is decrypted with Bob's private key
2. Team-password is encrypted with Alice's public key
3. Encrypted password saved as Teammember attribute


# User Bob creates account

![Create acc work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_creat_account.png)

1. Encrypted team-password is decrypted with Bob's private key
2. Plain-text account-password, usernam and attachment is encrypted with plain-text team-password
3. Encrypted account(password, username, attachment) saved as Account attributes


# User Bob reads account password

![Read acc pw as user work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_read_acc_pw_as_user.png)

1. Encrypted team-password is decrypted with Bob's private key
2. Encrypted account-password is decrypted with plain-text team-password


# User Bob login

![Login work-flow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_login.png)

1. Decrypt encrypted private RSA key with Bob's plain-text password
2. Save decrypted private RSA key in Session


**The private RSA key will never be saved in plain-text except in a session!**