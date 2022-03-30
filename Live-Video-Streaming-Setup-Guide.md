This Guide contains step-by-step instructions for livestream setup and removal for before and after projects. 

To set up a stream, complete the following steps:

[StreamGuys Setup](https://github.com/thallowell11/Design-Science/wiki/Live-Stream-Guide/#streamguys-setup)

[WOWZA Setup](https://github.com/thallowell11/Design-Science/wiki/Live-Stream-Guide/#wowza-setup)

[Wirecast Setup](https://github.com/thallowell11/Design-Science/wiki/Live-Stream-Guide/#wirecast-setup)

If you are having difficulty with your stream, see [Streaming Troubleshooting](https://github.com/thallowell11/Design-Science/wiki/Live-Stream-Guide/#streaming-troubleshooting)

Once a project is complete, please complete [Post-Project Stream Deactivation](https://github.com/thallowell11/Design-Science/wiki/Live-Stream-Guide/#post-project-stream-deactivation) to ensure that streams are available for use by future teams!

# Pre-Project Live Stream Setup

**Begin by determining which stream you will be using by filling out the Stream Assignment Log (LINK THIS)** 

### StreamGuys Setup
To get started, open the [StreamGuys Admin Portal](https://bliss.streamguys.com).

1. Log in with the credentials listed on the Employee Access Passwords. (LINK THIS) **DO NOT GIVE THIS INFORMATION TO THE CLIENT!**

   a. In the StreamGuys admin portal, click on the `User` tab, then select `Manage Users`.
![image](https://user-images.githubusercontent.com/29443630/160630949-3ff43c2e-8b57-432e-8b86-a78d24464add.png)

   b. Based on the stream you will be using, (e.g. Stream 1) filter the Users to find the appropriate Stream ID (e.g., Filter for "str1" to access dsstream1 ). Using any user related to that stream, click the `Edit` button to change the username.

![image](https://user-images.githubusercontent.com/29443630/160636886-17a97902-a234-4f9e-9a56-c355b4e478e8.png)

2. In the Edit User page, change the `User Name` field to something more appropriate for the client. For example, include the company or project name:

> > **Project:** Johnson & Johnson Vision Elita Lenticule 


> > **User Name:** JJSV-Elita

**DO NOT EDIT ANY OTHER FIELD ON THE EDIT USER PAGE**

When finished, click the `Submit` button.

*Note: Multiple users can log in with the same username and password, so you only need to change on username.*


3. **Setting Passwords for your users**

   a. Click the `User` tab and select `Change User Password`.
   
   b. In the `User Name` field, use the dropdown menu to find the user you made in the previous step (for us, this will be JJSV-ELITA). Create and confirm a password for that user, then click the `Submit` button. **Remember to copy and paste the User Name and Password into the email template below to send to the client.

![image](https://user-images.githubusercontent.com/29443630/160637127-b6cb9995-8aa2-4826-b27e-a48c88597bc7.png)

**NOTE: Passwords must conform to our IT policy: Minimum of 8 characters, use upper and lowercase letters, at least 1 number, and special characters like !@#$%^&*()_ are encouraged.**

> > **User Name:** JJSV-Elita

> > **New Password:** JnJL@serLent!cule2022

![image](https://user-images.githubusercontent.com/29443630/160637430-50f9c001-8ad8-4f45-a068-eb5ca96bcc4d.png)

   c. When finished, click `Logout` in the admin portal.



### WOWZA Setup

Now that you have set up your stream through StreamGuys, you need to activate your stream using the WOWZA Stream Manager. 

1. To begin, visit [WOWZA Stream Manager](http://designscience.streamguys1.com:8086/streammanager). If prompted, enter the credentials listed on the Employee Access Passwords. (LINK THIS). 

![image](https://user-images.githubusercontent.com/29443630/160640834-07f066fb-ee53-4bc2-b323-f97222df13b2.png)

2. Find your stream's Group ID and click `start receiving stream`.

![image](https://user-images.githubusercontent.com/29443630/160641034-ec7824c2-e87a-4ae3-996d-e35ecfe9ebc6.png)

3. **VERY IMPORTANT** In the Start Receiving Stream window, select `liverepeater`. In the Stream Name field, type your Stream ID and add `.stream` at the end.

![image](https://user-images.githubusercontent.com/29443630/160652651-0fbbfdfa-4975-48e5-93f7-e1431b29de5a.png)


### Send to Client!

Your stream is now active and ready to send to the client! Use the table and template below to send the correct link to the client.

|Stream # |Stream Player Link|
| ----------- | ----------- |
|Stream 1 | https://designscience-player.streamguys1.com/designscience/ds1/index.php |
|Stream 2 | https://designscience-player.streamguys1.com/designscience/ds2/index.php |
|Stream 3 | https://designscience-player.streamguys1.com/designscience/ds3/index.php |
|Stream 4 | https://designscience-player.streamguys1.com/designscience/ds4/index.php |
|Stream 5 | https://designscience-player.streamguys1.com/designscience/ds5/index.php |
|Stream 6 | https://designscience-player.streamguys1.com/designscience/ds6/index.php |
|Stream 7 | https://designscience-player.streamguys1.com/designscience/ds7/index.php |
|Stream 8 | https://designscience-player.streamguys1.com/designscience/ds8/index.php |
|Stream 9 | https://designscience-player.streamguys1.com/designscience/ds9/index.php |
|Stream 10 | https://designscience-player.streamguys1.com/designscience/ds10/index.php |

### Streaming Information Email Template 

Please find the streaming link and login information below: 

**Link:** https://designscience-player.streamguys1.com/designscience/ds4/index.php

**Username:** JJSV-ELITA

**Password:** JnJL@serLent!cule2022

 
A few things to note: 

* You can pass this information to anyone on your team that wants to access the stream. Multiple users can access the stream using this information. 

* There is a ~30 second delay to the stream versus what is happening in the testing room in real time.  

* The stream will not start until a session starts, so if you try to play the video and nothing appears, we have not yet started the stream on our end. The stream will start whenever we start a recording in the testing room. The stream will also stop when we stop the recording in the testing room.
 
* Depending on your computer’s settings, it may be necessary to refresh the page every so often to continue to access the stream throughout the day.  

* Let us know if there are issues accessing the video from the link, we can try to troubleshoot issues on our end if someone has trouble remotely.
 
### Wirecast Setup

Now that your stream has been set up on StreamGuys and activated on WOWZA, it's time to link your Wirecast computer with the streaming link.

1. On the streaming laptop, open the Wirecast file related to your project. (For detailed Wirecast setup, see LINK OTHER PAGE HERE)

2. In Wirecast, go to `Broadcast`-> `Broadcast Settings.
   a. Make sure the `rtmp address` and the `path to the project` checkboxes are checked, then click on the `rtmp address` line to highlight it.
   
   b. Ensure the following settings for the `rtmp address`: *Note you should only be changing the Stream #*

*Encoder preset:* **Flash 360p 16:9 (640x360)**

*Destination:* **RTMP Flash Server**

*Address:* **rtmp://50.31.145.126/ds-origin**

> > *Stream:* **dsstream#**

*User Agent:* **Wirecast/FM 1.0**

![image](https://user-images.githubusercontent.com/29443630/160656027-bf72639c-4339-42b7-9f82-24c4a0eb4a44.png)

**MAKE SURE TO SAVE YOUR WIRECAST FILE TO SAVE THESE SETTINGS!!!**


Hooray! Your stream should be up and running. To test, begin broadcasting on the Wirecast computer. Open the link and use the User Name and Password assigned to the project. You should see a stream now! If you don't follow the troubleshooting steps below

### Streaming Troubleshooting

# Post-Project Stream Deactivation

### Deactivate WOWZA Stream Manager

1. Deactivate the the stream using the [StreamGuys WOWZA Stream Manager](http://designscience.streamguys1.com:8086/streammanager)

   a. Find your stream's Group ID and click `stop receiving stream`

![image](https://user-images.githubusercontent.com/29443630/160657800-6e847302-0ffc-4f3d-9eeb-eee5ce78471c.png)

### Change Usernames in StreamGuys

1. Change the usernames for your project back to the defaults through the [StreamGuys Admin Portal](https://bliss.streamguys.com/)

   a. Open `Manage Users`.

   b. Filter by the User Name you created for the project (e.g. JJSV-ELITA)

   c. Change **ONLY** the `User Name` to match the `Middle Name` field. It should look something like `str4-user0`

![image](https://user-images.githubusercontent.com/29443630/160658770-6653a35e-09e5-4fd7-a6d3-3fe8a5130f6c.png)

2. Click `Submit` and you are all done!

**DO NOT FORGET TO REMOVE YOUR PROJECT AND TEAM FROM THE STREAM ASSIGNMENT LOG!**
