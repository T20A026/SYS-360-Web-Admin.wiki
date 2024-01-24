## SSH Keys

SSH keys in AWS are cryptographic key pairs used for secure access to virtual instances, such as EC2 instances. They consist of a public key, which is associated with an AWS Identity and Access Management (IAM) user, and a private key that remains confidential. This key pair ensures a secure and encrypted connection between the user and the AWS instance, enhancing the overall security of remote access.



To create your key pair

Navigate to the Amazon EC2 Console from the AWS Console (select EC2 from the Services pane)
In the navigation pane, Create key pair


For File format, choose the format in which to save the private key. To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.


The private key file is automatically downloaded by your browser. The base file name is the name you specified as the name of your key pair, and the file name extension is determined by the file format you chose.

Save the private key file in a safe place as you cannot get it back

If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it.

```chmod 400 my-key-pair.pem```

