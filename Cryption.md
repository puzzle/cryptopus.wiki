#Caption

![Caption](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/caption.png)

| Name | Description |
|:------------|:-----------------|
|private_key encrypted|Private RSA key encrypted with user's password|
|private_key|Unencrypted private RSA key to decrypt team passwords|
|public_key|Public RSA key to encrypt team passwords|
|Plain-text password|User's password as plain-text|
|Hash-password|User's hashed password|


# Create new User

![Create New User workflow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_create_user.png)

1. A new RSA key pair is generated
2. RSA private key is encrypted with user's password
3. RSA key pair saved as User attributes
