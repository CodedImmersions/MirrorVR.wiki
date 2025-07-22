[<- Back](https://github.com/TheTechWiz5305/MirrorVR/wiki)

# Mirror VR Installation
Welcome to the MirrorVR Setup!

> [!IMPORTANT]  
> **Make sure you delete the PhotonVRManager, PhotonVR Player Spawner, PhotonVRVoice, and Voice Logger GameObjects from your scene before proceeding.**


## Dependencies
- **Newtonsoft.Json**
  - Make sure you have this installed. To install, go to `Window > Package Manager`, then hit the `+` icon in the top left, then `Add package by name...`, then type in `com.unity.nuget.newtonsoft-json`, and hit `Add` or `Install`.
- **Unity Version**
  - The recommended Unity version for MirrorVR is Unity 6+, but you should be able to use this package with no issues if you are on Unity 2021.3.35f1+.
- **Universal Render Pipeline**
  - It is recommended to have URP installed before installing this package. It's not required, it's just a suggestion.

> [!TIP]
> It is recommended to use [OPS Obfuscator](https://assetstore.unity.com/packages/tools/utilities/obfuscator-pro-89589) with MirrorVR to get the best game security possible for free.



> [!CAUTION]
> If you have any obfuscators, make sure the following namespaces are added to the skipped namespaces list:
>
> `Mirror`, `Mirror.VR`, `MetaVoiceChat`, `EpicTransport`

## Installation Steps

1. Download the latest version of [Mirror](https://github.com/MirrorNetworking/Mirror) and put it into your game.
2. Get the [latest MirrorVR package](https://github.com/TheTechWiz5305/MirrorVR/releases) and put it in your game.
3. Go to `Assets/MirrorVR` in your Unity Project. That is where the package is located. 
4. Go inside the `Prefabs` folder, and drag the Network Manager prefab into your scene.

 
   ![image](https://github.com/user-attachments/assets/0a76b9be-e25b-4e65-b064-97836dc462bf)


5. Click on the Network Manager object, and assign the Player Transforms.


   ![image](https://github.com/user-attachments/assets/545b590d-e3f7-457a-a965-d657c9476636)

6. Now to get the actual networking working. Go to the [Epic Games Dev Portal](https://dev.epicgames.com/portal), sign in, and create an organization.


   ![image](https://github.com/user-attachments/assets/8a7ebb05-733c-4302-89a0-4e868b674007)

7. Scroll down and hit the blue `Create Product` button. 


   ![](https://github.com/user-attachments/assets/02401a0f-be56-4180-b52b-6eb53242bc7e)

8. Now name your product, it should be your game's name. Then, hit the blue `Create` button.


   ![image](https://github.com/user-attachments/assets/be5e2c5d-1092-4039-8df1-ed59ec0e149b)

9. Now wait for the product to be created. Once it's done, click on your product.


   ![image](https://github.com/user-attachments/assets/063cb488-bacb-468c-968b-7a1a7c3147ce)

10. Now, on the left-hand side of your screen, click on the `Product Settings` tab.


   ![image](https://github.com/user-attachments/assets/046ad9ac-a990-4363-b3c9-99a32da4a3a4)

11. Now towards the center of your screen, click the `Clients` tab. 


   ![image](https://github.com/user-attachments/assets/6c6a23e4-c7c0-499d-a6d9-44f13bcb626d)

12. Now once you get this popup, hit `Review & Accept`. Now scroll down to the bottom to the text on the left-hand side, then on the bottom right, hit `Accept`.


   ![image](https://github.com/user-attachments/assets/0628aae1-295b-4d21-9191-817624ddf1d9)

   ![image](https://github.com/user-attachments/assets/200d7dd5-30de-4e19-926a-eb87ab3928e2)

13. Now click the `Clients` tab again, and scroll past the warnings. At the right side of the screen, click the blue `Add new client` button.


  ![image](https://github.com/user-attachments/assets/3fc1a9c0-2a31-432a-bce9-cb9691e70e94)


  ![image](https://github.com/user-attachments/assets/afcee1b6-9cb4-4866-b27f-6ef470ea31a9)

14. Now put the Client Name as `Client`, then hit the blue `Add new client policy` button.


   ![image](https://github.com/user-attachments/assets/cd762fa8-aa1d-46a3-bdcd-9c8a6ec47e56)

15. Set the client policy name as `Policy`, and the policy type as `Peer2Peer`. Then, at the bottom right of your screen hit the blue `Add new client policy` button.


   ![image](https://github.com/user-attachments/assets/1fa4a72d-47dd-4cc2-b4d9-c9cd5d629fe3)

16. Now back to the client. We don't need the `Trusted Server` or  `Epic Account Service` categories so we can skip those, and just hit the blue `Add new client` button.


   ![image](https://github.com/user-attachments/assets/aa5c9e9a-2af1-46cd-b54d-9fca358332f5)

17. Jeez this is a long process. Next, we need to go to the `Epic Account Services` tab, so on the left-hand side of your screen, click the `Epic Account Services` tab.


   ![image](https://github.com/user-attachments/assets/d8cd5cb5-8577-4517-8871-63018dcd37ca)

18. Review and accept the terms again as we did on step 11.


   ![image](https://github.com/user-attachments/assets/7111d75d-b0ba-482e-8268-32bfb511e087)

19. Now let's create a new application. Hit the blue `Create Application` button.


   ![image](https://github.com/user-attachments/assets/f36ce382-1cd3-46c7-8165-b756739fd862)

20. We don't need to do anything in the `Brand Settings` tab, so go up to the top right of your screen, and select the `Permissions` tab.


   ![image](https://github.com/user-attachments/assets/ae4a1a6b-233a-4595-bdd5-df54b3353544)

21. Now make sure `Basic Profile`, `Online Presence`, `Friends`, and `Country` are all enabled, and hit `Save Changes` at the bottom.


   ![image](https://github.com/user-attachments/assets/c6111dea-3688-4743-a11a-0ddecda5618b)

22. Now go to the `Linked Clients` tab.


   ![image](https://github.com/user-attachments/assets/bc659257-a11d-46b5-99ae-4c28f47eda8c)

23. Select your client, and hit `Save Changes`.


   ![image](https://github.com/user-attachments/assets/5bd50e60-d1e3-45e5-b76f-067aa38e423a)

24. Now at the top left of your screen, hit the black `Back to Epic Account Services` button.


   ![image](https://github.com/user-attachments/assets/cfabf8b7-a044-45be-b4d0-1c3acb685b9c)

25. Now go back to the `Product Settings` tab.


   ![image](https://github.com/user-attachments/assets/acb519b7-83fb-4721-856c-d57991803f94)

26. Now scroll down, and you should see all of your keys.
> [!CAUTION]
> **DO NOT** share your keys with <ins>ANYONE</ins>!

   ![image](https://github.com/user-attachments/assets/2fcf3824-a191-4b4d-882f-380f558cbe45)

27. Now put all of your keys into the `MirrorVRManager` script in Unity.
> [!TIP]
> If you have multiple sandboxes and deployments, make sure you use the `Live` sandbox/deployment.

   ![image](https://github.com/user-attachments/assets/e304c5be-adc4-4184-aeb4-e15747fbb36f)

28. Now we need to set up a few things with Meta, to make this secure. Make sure you have the [Meta XR All-in-One SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-all-in-one-sdk-269657) installed in your project.

29. Now at the top of Unity, go to the `Meta` or `Oculus` tab, depending on what version you have, then `Platform`, then `Edit Settings`. Now a window should be open in the Inspector.


   ![image](https://github.com/user-attachments/assets/a1db1a19-044a-4f54-b273-a73da86b8ce5)

30. Now depending on whether your game is already on app lab or not, your app IDs might not be filled in. Let's go ahead and fill all of it in. Hit the `Create / Find your app on developer.oculus..com/manage` button, and sign in when the tab opens.


   ![image](https://github.com/user-attachments/assets/1468fb1f-f1fd-4d8d-a88a-f1b9574421b2)

31. Now create an app or use an existing app, and open it.

32. Now we have a few things to do here. On the left side of your screen, go under the `Requirements` tab, and hit the `Data Use Checkup tab.`


   ![image](https://github.com/user-attachments/assets/0ad21062-2643-4786-8e91-98e1ef5d3d71)

33. You may have to do Age group self-certification first, go ahead and do that. If you have to do it, there will be a warning at the top of your screen. If you don't see it, you can go ahead and move to step 34!

34. Now we want to make sure you have `User ID` and `User Profile` enabled, or EOS will not work correctly. Hit the add button to the right of the `User ID` label, let's do that first.


   ![image](https://github.com/user-attachments/assets/ca964506-1798-47eb-b8d6-6edd4581068e)

35. Now under Usage, select `Use Peer-to-Peer Networking`, and then write a description about your use case, then hit `Add to request`.


   ![image](https://github.com/user-attachments/assets/3585119d-41d4-4e59-9cb4-41d9ee065515)

36. Now we do the same, but for `User Profile`.


   ![image](https://github.com/user-attachments/assets/ab01e650-cd70-430c-b3be-b43297d1b254)

37. Now at the top right of your screen, hit the blue `Submit requests` button, and do the whole form thing that pops up. Then wait to move to step 38 until you are approved. It shouldn't take too long, usually, it's at most 20 minutes.


   ![image](https://github.com/user-attachments/assets/477a8bad-f944-405f-ad57-7a3a556bc1e8)

38. Now that you have the Data Use Checkup stuff done, go to the `Development` dropdown, then the `Test Users` tab.


   ![image](https://github.com/user-attachments/assets/3f214212-9291-485b-8ec7-f2822659e1cf)

39. Now at the top right of your screen, hit the green `Add Test User` button.


   ![image](https://github.com/user-attachments/assets/6dfaad4d-426b-465c-9cdb-a81061691690)

40. Configure it how you want, but make sure you put your password somewhere for later, then hit `Submit` at the bottom.

41. Now copy the email in the email column, paste it into the `Test User Email` slot, and put your password in the `Test User Password` slot. Don't hit login yet, because now we need to get some credentials.


   ![image](https://github.com/user-attachments/assets/e108cebb-202d-4c66-b105-6ec043bdf632)

42. Now go back to your browser, and now go to the `API` tab, just above `Test Users`.


   ![image](https://github.com/user-attachments/assets/88b33cf2-4cd7-4417-8ab9-8158e569915b)

43. Now copy the `App ID`, go back into Unity, paste the app ID in both slots, then hit the login button below.
> [!CAUTION]
> **DO NOT** share your keys with <ins>ANYONE</ins>!


   ![image](https://github.com/user-attachments/assets/8f2b9304-cc4e-4d95-8a37-bd0098491362)

44. Now two more things in the Epic Dev Dashboard. Make sure you are still in `Product Settings`, and then go to the `Identity Providers` tab.


   ![image](https://github.com/user-attachments/assets/02305f9a-62f5-419e-b5da-a468c576666c)

45. Now hit the blue `Add Identity Provider` button.


   ![image](https://github.com/user-attachments/assets/dd815da2-11b6-416d-83bd-a6695c75250f)

46. Make the identity provider `Oculus`, write a description, make the Environment `Quest`, and put in your App ID and App Secret back from the Meta APIs tab, then hit `Save & Exit` at the bottom of your screen.
> [!CAUTION]
> **DO NOT** share your keys with <ins>ANYONE</ins>!


   ![image](https://github.com/user-attachments/assets/28dbbf0e-65d2-41c9-80c8-7ec221c19c7d)

47. Now up where you selected `Identity Providers`, select `Sandboxes`.


   ![image](https://github.com/user-attachments/assets/c3ec9219-2541-4f7d-b55f-05690902ca4d)

48. Now go to the `Live` label, and all the way to the right of it, there is a button called `Identity Providers`. Click it.


   ![image](https://github.com/user-attachments/assets/68b972d6-cc2d-4f01-a251-9290a090b176)

49. Scroll down in that panel until you find the Oculus header. Click the dropdown and select your app.


   ![image](https://github.com/user-attachments/assets/f21855b0-1767-40c2-80d1-f14a48df506d)

50. Now hit the X at the top right.


51. Now go back to your MirrorVRManager, and let's fill in your encryption key.


   
  ![image](https://github.com/user-attachments/assets/8f764689-ea51-4b87-86c7-cd16e7d97e86)

52. Go to [this website](https://generate.plus/en/hex/secret-key) to generate an encryption key. This will be used to initialize Title Storage.


53. Fill it into the Encryption Key Field on your MirrorVRManager, and you are done! Good job!