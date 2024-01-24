# SSH Keys

SSH keys in AWS are cryptographic key pairs used for secure access to virtual instances, such as EC2 instances. They consist of a public key, associated with an AWS Identity and Access Management (IAM) user, and a private key that remains confidential. This key pair ensures a secure and encrypted connection between the user and the AWS instance, enhancing the overall security of remote access.

## Creating Your Key Pair

1. **Navigate to the Amazon EC2 Console:**
   - Go to the [AWS Console](https://aws.amazon.com/).
   - Select EC2 from the Services pane.

2. **In the Navigation Pane, Create Key Pair:**
   - In the navigation pane, click on "Create Key Pair."

3. **Choose File Format:**
   - For File format, choose the format in which to save the private key.
   - To save the private key in a format usable with OpenSSH, choose `pem`.
   - To save the private key in a format usable with PuTTY, choose `ppk`.

4. **Automatic Download:**
   - The private key file is automatically downloaded by your browser.
   - The base file name is the name you specified for your key pair, and the file name extension is determined by the file format you chose.

5. **Save Private Key Securely:**
   - Save the private key file in a secure location as it cannot be retrieved once lost.

6. **Set Permissions (for macOS/Linux):**
   - If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it:
     ```bash
     chmod 400 my-key-pair.pem
     ```


## Security Group

1. **Navigate to the EC2 Dashboard:**
   - Go to the [AWS Management Console](https://aws.amazon.com/).
   - Click on "Services" and select "EC2" under the "Compute" section.

2. **Access the Security Groups Section:**
   - In the EC2 Dashboard, click on "Security Groups" in the left-hand navigation pane.

3. **Click on "Create Security Group":**
   - On the "Security Groups" page, click the "Create Security Group" button.

4. **Fill in Security Group Details:**
   - Provide a name and description for your security group.
   - Choose the VPC (Virtual Private Cloud) for which you want to create the security group.

5. **Configure Inbound Rules:**
   - Specify inbound rules to control incoming traffic.
   - Click "Add Rule" for each rule you want to add, specifying the protocol, port range, and source IP.

6. **Configure Outbound Rules:**
   - Specify outbound rules to control outgoing traffic.
   - Click "Add Rule" for each outbound rule, specifying the protocol, port range, and destination IP.

7. **Review and Create:**
   - Review the configuration to ensure it meets your requirements.
   - Click the "Create Security Group" button.

8. **Associating Security Group:**
   - After creation, you can associate the security group with your EC2 instances by selecting them and navigating to the "Actions" menu.

9. **Verify Security Group:**
   - Ensure that the new security group appears in the list with the correct rules.
