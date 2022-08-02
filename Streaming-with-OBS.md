This page describes how to set up and stream CETI events to YouTube using Open Broadcaster Software (OBS). [Click here for StreamYard instructions](/ceti-institute/ceti-techlab/wiki/Streaming-with-StreamYard).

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

<!--- ### Audio Hardware
<img width="560" alt="rode" src="https://user-images.githubusercontent.com/48568027/178642922-2dbe40a6-9210-45ae-8a85-7dc4d4a0ebf6.png">

* RØDE microphones connect to Zoom Q2 cameras.
  + Power on both devices by pressing the Ø key on the edge of the device.
  + The unit with the visual display connects to the Zoom Q2 camera.
  + The other unit is a lapel microphone.
  + [Here is the user guide.](https://rode.com/en/user-guides/wireless-go-ii)
  + Charge these devices at the end of the day. -->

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
* Share the link to the CETI Discord server.

### Starting in OBS

* Follow YouTube instructions above.
* Select the `Intro` scene for the beginning of the stream.
* Press the `Start Streaming` button.
* Verify the stream is running on another device.

## Managing Scenes

* Use scene buttons or hotkeys to switch scenes.
* Make sure audio levels are mostly in the range highlighted in the red box below. 

![](obs_audio.png)

## Stopping the Stream

* Press the `Stop Streaming` button.

## Uploading the Footage

Locate the completed video file by navigating to `Users\cetiadmin\Videos`. This location is the file explorer's `Quick access` dropdown as `Videos`.

Give the video file a meaningful name and drop it in `visual comms - enchanted tech 22  -> Streamed Videos`. This location is bookmarked in Edge.

# Troubleshooting

## Sources not showing up

If a source isn't presenting on screen, click `Deactivate` and `Activate`. 

Verify that the cameras are plugged in, powered on, and in `Webcam Mode`.

## Presenter's wifi not working

Have the presenter plug into the ethernet cable at the podium desk.

## Presenter's image covering presentation text

In the `Sources` pane, rearrange the order of sources using the up and down arrows. **Do not** toggle the source visibility with the eye icon. This will also remove audio from the stream.


