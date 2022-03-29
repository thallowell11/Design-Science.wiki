Welcome! This How-To Guide provides step-by-step instructions to set up a video capture system and troubleshooting tips to help figure out what went wrong!

To jump straight to the full video setup image, click [here.](https://github.com/thallowell11/Design-Science/wiki/Video-System-Setup-and-Connections/#2-camera-setup)

This guide begins with a description of each piece of equipment, followed by their connection schematics. This setup guide can be used for testing rooms and travel kits alike, although exact setups may differ depending on individual project needs. Happy connecting!

## Equipment List
* Video Cameras
* T-C2-750
* 1:4 HDMI Splitter
* Mini Converter - HDMI to SDI
* Black Magic Intensity Shuttle
* Atomos Samurai
* Zoom H2next Handy Recorder
* Wirecast Laptop

### Video Cameras

![image](https://user-images.githubusercontent.com/29443630/160661627-5175d5d1-10a9-4a0a-aebd-1faff2ffba6d.png)

We use a variety of video cameras to record images directly onto SD cards, stream using wirecast, and transmit images to other screens. Video cameras include: 

* **Handheld HD cameras:** placed on tripods or camera mounts to capture 
* **Pan/tilts:** can be preset to capture different views at the push of a button
* **Sled-cam**: Small camera mounted on a mirror or small device to capture mobile device usage
* **Webcams**

### T-C2-750

![image](https://user-images.githubusercontent.com/29443630/160661671-f2ae4b40-6859-42cd-b791-87d48d15cd9c.png)

The C2-750 manipulates the way the multiple camera images are viewed on the wirecast screen. 1 to 2 T-C2-750 units can be used depending on how many cameras are required for the study. A maximum of 2 cameras are connected to each, so a 3-camera setup requires 2 T-C2-750 units to capture.

* Changing menu options allows images to be cropped, layered, zoomed in/out, hidden, scaled, and moved on the screen to capture the desired image.

* Cameras connect directly into the T-C2-750 through HDMI/DVI cables/converters.

* Clicking the preset buttons (PRE 1 and PRE2) will toggle different image layouts. If you make a change to the preset, hold down on the desired preset button until a **BEEP** is heard to save your presets.

### 1:4 HDMI Splitter

![image](https://user-images.githubusercontent.com/29443630/160662770-b6d749c7-3475-48d6-80bc-6f0676e67c2e.png)

The 1:4 HDMI splitter allows a single source to be sent to 4 seperate displays at the same time. For the purpose of the video setup, the 1:4 HDMI splitter receives the captured video signal from the T-C2-750 output and sends it to:

* Wirecast computer
* Samurai
* External monitor (e.g. the TV in the back room)

### Mini Converter - HDMI to SDI

![image](https://user-images.githubusercontent.com/29443630/160663467-df3d3e8a-28b6-415d-9122-5b5979532b4e.png)

The mini-converter allows the signal coming from the 1:4 HDMI splitter to be converted from HDMI to SDI (Serial Digital Interface). This format is how the Samurai captures the video feed and allows us to back up the video in real time.

One of the HDMI outputs from the splitter goes into the HDMI-SDI converter, which then connects to the Samurai with an SDI connector.

### Black Magic Intensity Shuttle

![image](https://user-images.githubusercontent.com/29443630/160670169-1e786bd4-3fcd-4cc1-89ff-aff6809a3a78.png)

The Intensity Shuttle (from Black Magic) is an HD/SD video capture and playback device that captures and compiles the converted camera signals and transmits them via USB to the Wirecast computer.

The Intensity Shuttle is often the culprit for many video capture issues. Try disconnecting the blue USB cord from the Wirecast computer and Intensity Shuttle, then replug and open the Wirecast file again.

### Atomos Samurai

![image](https://user-images.githubusercontent.com/29443630/160675902-e3bb1e62-ad72-497c-bb21-d517c303f3fd.png)

The Samurai is a secondary backup device that will continue to record the video and audio feed if the Wirecast system fails. If Wirecast footage is corrupted, the Samurai file can be converted and used as a replacement. The Samurai also captures the data at a higher bit rate, which allows for higher resolution footage, if the client requests.

### Zoom H2next Handy Recorder

![image](https://user-images.githubusercontent.com/29443630/160676187-e7d45299-1ba2-4654-8db5-9e44f37e4793.png)

The H2next Handy recorder is a portable recording device that we use to capture audio feeds during study sessions. *Note there are other recording microphones in some testing rooms! They function in similar ways.*

The audio device splits into 2 different paths leading to the Wirecast computer and Samurai.

### Wirecast Laptop

![image](https://user-images.githubusercontent.com/29443630/160676422-81deaafe-bf2f-4079-a3fe-b6395c058f92.png)

The Wirecast computer runs software designed to record multiple video sources in sync. This allows us to collect data during HF studies on and off site. The Wirecast software also streams the data to our streaming links for livestream viewing.

A few notes about the Wirecast computers:

* DO NOT update any software onto the Wirecast computer

* DO NOT log into the interned using a Wirecast computer

* The C: drive on the computer should have a minimum of 80GB of space to avoid losing data during the study.

## 2 Camera Setup


