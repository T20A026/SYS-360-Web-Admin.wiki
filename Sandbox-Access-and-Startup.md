## AWS Access


### Access the Console

To Access the AWS sandbox console, first access the workbench page, from the modules section of the AWS canvas page.

Once you have access click the "AWS" button at the top right to open the AWS Console web page for the sandbox session.

![image](https://github.com/T20A026/SYS-360-Web-Admin/assets/70958837/93a3de81-b9de-41cc-8aa6-4cf20302093b)

You now have access to the Console from the newly open tab, and the CLI for the instance from the original page.

### Create a new instance

To create a new Instance/VM, click on "Launch a Virtual machine" from the "Build a solution" section of the Console Home

![image](https://github.com/T20A026/SYS-360-Web-Admin/assets/70958837/32c0330f-d0f9-4ca8-ab62-89b8ff48d8c2)

Now configure the name, instance type, and security group from the new wizard page that was opened.

![image](https://github.com/T20A026/SYS-360-Web-Admin/assets/70958837/5eb2e58e-a447-4243-b860-bf9274d0b690)

Make sure to select the correct SSH keys for access

Now you can download the corresponding key from the original Workbench page, by selecting Details > Show, and downloading the .PEM key

Using this key you can ssh to the box from power shell with the "-i" flag to specify the key.


