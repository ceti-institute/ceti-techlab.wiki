This page describes how to set up and stream CETI events to YouTube using Open Broadcaster Software (OBS) and StreamYard. [Click here to skip to the StreamYard section](#starting-in-streamyard).

# Initial Streaming Setup

## Youtube Setup

* Log in to CETI Youtube. Use either a personal account with permission or creative@ceti.institute.
* You can schedule events ahead of time in YouTube interface.
* [Here is the YouTube Studio help documentation.](https://support.google.com/youtube/topic/9257891?hl=en&ref_topic=9257610)

## OBS Setup

You can find OBS help documentation [here](https://obsproject.com/wiki/OBS-Studio-Overview).

### Streaming Setup

* Verify that the Stream Key from YouTube is entered in OBS.
  * Set `Settings -> Stream -> Service` to `YouTube - RTMPS`

### Local Recording

* Set `Settings -> Output -> Recording -> Recording Format` to `mkv`
  * MKV can be recovered if the screen crashes.
  * Can be "remixed" to MP4 for editing.
  * Can be uploaded after each stream or after each institute.

 


# Initial Scene/Source Setup

## OBS Scenes/Source

* `Scenes` are different shots/compositions made up multiple sources.
* `Sources` are individual devices, images, text, etc.

### Hotkeys

Switch between scenes by creating hotkeys at `Settings -> Hotkeys -> Scene`. 

## Hardware Setup
A/V devices are stored in the cabinet by the lab entrance and in the closet. 

### Audio Hardware
<img width="560" alt="rode" src="https://user-images.githubusercontent.com/48568027/178642922-2dbe40a6-9210-45ae-8a85-7dc4d4a0ebf6.png">

* RØDE microphones connect to Zoom Q2 cameras.
  + Power on both devices.
  + The unit with the visual display connects to the Zoom Q2 camera.
  + The other unit is a lapel microphone.
  + [Here is the user guide.](https://rode.com/en/user-guides/wireless-go-ii)
  + Charge these devices at the end of the day. 

### Video Hardware

#### Zoom Q2 cameras (video/audio)
![](zoom_Q2.png)
* Power on by pressing the Play button.
* Press record to enter `Webcam` mode.


![](Q2_webcam_squares.jpg)

To adjust the input levels of sight and sound, press the `SCENE` and `AUTOGAIN` buttons. 

#### Elgato HD60 S+ (HDMI capture)

![](el_gato.png)
This device captures the presenter's laptop. It sits between their laptop, the streaming laptop, and the projector, and shows up as an OBS source.

* Connect the presenter's laptop to `HDMI IN`.
* Connect the streaming laptop to `USB OUT`.
* Connect the projector to `HDMI OUT`.

[Here is the Elgato user guide.](https://help.elgato.com/hc/en-us/articles/360032701052-Elgato-Game-Capture-HD60-Manual-and-User-s-Guide#link01)

# Running the Stream

## Starting Streaming

### Starting in YouTube

* Visit the CETI "YouTube Studio" page. (https://studio.youtube.com/)
* Update the stream title.
* Hit the `Go Live` button in the upper right corner.
* YouTube will be waiting for OBS to start.


### Starting in OBS

* Follow YouTube instructions above.
* Press the `Start Streaming` button.
* Verify the stream is running on another device.

## Managing Scenes

* Use scene buttons or hotkeys to switch scenes.
* Make sure audio levels are mostly in the range highlighted in the red box below. 

![](obs_audio.png)

## Stopping the Stream

* Press the `Stop Streaming` button.

### Starting in StreamYard

While OBS is a hub for physical sources, StreamYard is a hub for virtual sources, where speakers teleconference into an online stream. 

CETI's StreamYard account settings have already been configured. The account is accessed using the creative@ceti.institute email.

[Here is the StreamYard help site.](https://support.streamyard.com/hc/en-us)

* For the scheduled event you are streaming, click `Enter Studio`.
* Enter the display name `CETI`.
* To share an access link with a presenter, click `Invite` and copy the link.
* When ready to broadcast, click `Go live` in the upper-right corner.

![](go_live.png)

The audio and video sources should already be set up for the CETI account. Add and remove the appropriate sources to the stream.

### Add/Remove Screen Elements

* Add/remove screen crop: `Settings -> Layouts -> Crop solo layout`
* Add/remove banners: right-hand side `Banners -> Show/Hide/Create a banner`
* Add/remove logos/background: right-hand side `Brand`
