#Caption

![Caption](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/caption.png)

| Name | Description |
|:------------|:-----------------|
|private_key encrypted|This is an encrypted private_key|
|private_key| This key is used to decrypt passwords|
|public_key|This key is used to decrypt passwords|
|Clear-text password|A normal password|
|Hash-password|A password which is encrypted|


# Create new User

![Create New User workflow](https://raw.githubusercontent.com/wiki/puzzle/cryptopus/img/workflow_create_user.png)

1. A new RSA key pair is generated
2. RSA key is encrypted with password from user
3. RSA key pair saved as User attributes
