## JSON Realm configuration:
[realm-export.json](https://github.com/user-attachments/files/18521077/realm-export.json)

## Import steps
In order to configure keycloak server with all the secrets, identity providers and clients Keycloak has an import feature to make this process seamless.

All you need to do is create a REALM with the name 'ERAS':

![image](https://github.com/user-attachments/assets/5fc05d77-a819-41e3-ac0e-ded4f2a0736b)


![image](https://github.com/user-attachments/assets/fc8c423f-6e95-46f4-85af-31c3bfe917a4)

And select the realm json file provided here.

![image](https://github.com/user-attachments/assets/f5364eb6-1164-4688-8bf3-c60760e43399)

In the case you already have the REALM created and want to update or go back to the initial configuration (only an admin and a general client with their respective roles). 
You can go to the REALM settings in the left menu:

![image](https://github.com/user-attachments/assets/1ee9d66d-7aba-447d-8aa1-d18f3996a81a)

And do a pratial import from the action menu on the right:

![image](https://github.com/user-attachments/assets/d4b848c8-edf7-48d5-bde8-b208a33160ed)

Select the file provided here and overwrite the current configurations:

![Screenshot 2025-01-23 091901](https://github.com/user-attachments/assets/1adc6ebf-bb21-454b-92b3-dedf32e2ba51)

A detailed summary will be displayed and you are done.
![Screenshot 2025-01-23 091917](https://github.com/user-attachments/assets/05ac7ff5-d169-443e-a472-04786b2acb4d)


