# Welcome to the MirrorVR wiki!
MirrorVR is a Mirror Plugin but for VR. It uses an edited version of the [Epic Online Transport](https://github.com/Ludogram/EpicOnlineTransport) to get 100% free networking.

## Installation
1. Download the latest version of [Mirror](https://github.com/MirrorNetworking/Mirror) and put it into your game.
2. Get the [latest MirrorVR package](https://github.com/TheTechWiz5305/MirrorVR/releases) and put it in your game.
3. In your Unity Project, go to `Assets/Mirror/Transports/MirrorVR`. That is where the package is located. 
4. Go inside the `Prefabs` folder, and drag the Network Manager prefab into your scene.

 
   ![image](https://github.com/user-attachments/assets/0a76b9be-e25b-4e65-b064-97836dc462bf)


5. Click on the Network Manager object, and assign the Player Transforms.


   ![image](https://github.com/user-attachments/assets/545b590d-e3f7-457a-a965-d657c9476636)

5. Now to get the actual networking working. Go to the [Epic Games Dev Portal](https://dev.epicgames.com/portal), sign in, and create an organization.


   ![image](https://github.com/user-attachments/assets/8a7ebb05-733c-4302-89a0-4e868b674007)

6. Scroll down and hit the blue `Create Product` button. 


   ![](https://github.com/user-attachments/assets/02401a0f-be56-4180-b52b-6eb53242bc7e)

7. Now name your product, it should be your game's name. Then, hit the blue `Create` button.


   ![image](https://github.com/user-attachments/assets/be5e2c5d-1092-4039-8df1-ed59ec0e149b)

8. Now wait for the product to be created. Once it's done, click on your product.


   ![image](https://github.com/user-attachments/assets/063cb488-bacb-468c-968b-7a1a7c3147ce)

9. Now, on the left-hand side of your screen, click on the `Product Settings` tab.


   ![image](https://github.com/user-attachments/assets/046ad9ac-a990-4363-b3c9-99a32da4a3a4)

10. Now towards the center of your screen, click the `Clients` tab.


   ![image](https://github.com/user-attachments/assets/6c6a23e4-c7c0-499d-a6d9-44f13bcb626d)

11. Now once you get this popup, hit `Review & Accept`. Now scroll all the way down to the bottom to the text on the left-hand side, then on the bottom right, hit `Accept`.


   ![image](https://github.com/user-attachments/assets/0628aae1-295b-4d21-9191-817624ddf1d9)

   ![image](https://github.com/user-attachments/assets/200d7dd5-30de-4e19-926a-eb87ab3928e2)

12. Now click the `Clients` tab again, and scroll past the warnings. At the right side of the screen, click the blue `Add new client` button.


  ![image](https://github.com/user-attachments/assets/3fc1a9c0-2a31-432a-bce9-cb9691e70e94)


  ![image](https://github.com/user-attachments/assets/afcee1b6-9cb4-4866-b27f-6ef470ea31a9)

13. Now put the Client Name as `Client`, then hit the blue `Add new client policy` button.


   ![image](https://github.com/user-attachments/assets/cd762fa8-aa1d-46a3-bdcd-9c8a6ec47e56)

14. Set the client policy name as `Policy`, and the policy type as `Peer2Peer`. Then, at the bottom right of your screen hit the blue `Add new client policy` button.


   ![image](https://github.com/user-attachments/assets/1fa4a72d-47dd-4cc2-b4d9-c9cd5d629fe3)

15. Now back to the client. We don't need the `Trusted Server` or  `Epic Account Service` categories so we can skip those, and just hit the blue `Add new client` button.


   ![image](https://github.com/user-attachments/assets/aa5c9e9a-2af1-46cd-b54d-9fca358332f5)

16. Jeez this is a long process. Next, we need to go to the `Epic Account Services` tab, so on the left-hand side of your screen, click the `Epic Account Services` tab.


   ![image](https://github.com/user-attachments/assets/d8cd5cb5-8577-4517-8871-63018dcd37ca)

17. Review and accept the terms again like we did on step 11.


   ![image](https://github.com/user-attachments/assets/7111d75d-b0ba-482e-8268-32bfb511e087)

18. Now let's create a new application. Hit the blue `Create Application` button.


   ![image](https://github.com/user-attachments/assets/f36ce382-1cd3-46c7-8165-b756739fd862)

19. We don't need to do anything in the `Brand Settings` tab, so go up to the top right of your screen, and select the `Permissions` tab.


   ![image](https://github.com/user-attachments/assets/ae4a1a6b-233a-4595-bdd5-df54b3353544)

20. Now make sure `Basic Profile`, `Online Presence`, `Friends`, and `Country` are all enabled, and hit `Save Changes` at the bottom.


   ![image](https://github.com/user-attachments/assets/c6111dea-3688-4743-a11a-0ddecda5618b)

21. Now go to the `Linked Clients` tab.


   ![image](https://github.com/user-attachments/assets/bc659257-a11d-46b5-99ae-4c28f47eda8c)

22. Select your client, and hit `Save Changes`.


   ![image](https://github.com/user-attachments/assets/5bd50e60-d1e3-45e5-b76f-067aa38e423a)

23. Now at the top left of your screen, hit the black `Back to Epic Account Services` button.


   ![image](https://github.com/user-attachments/assets/cfabf8b7-a044-45be-b4d0-1c3acb685b9c)

24. Now go back to the `Product Settings` tab.


   ![image](https://github.com/user-attachments/assets/acb519b7-83fb-4721-856c-d57991803f94)

25. Now scroll down, and you should see all of your keys.
> [!CAUTION]
> **DO NOT** share your keys with __ANYONE__!

   ![image](https://github.com/user-attachments/assets/2fcf3824-a191-4b4d-882f-380f558cbe45)

26. Now put all of your keys into the `MirrorVRManager` script in Unity.


   ![image](https://github.com/user-attachments/assets/e304c5be-adc4-4184-aeb4-e15747fbb36f)
