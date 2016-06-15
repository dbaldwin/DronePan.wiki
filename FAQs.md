#### What programs do you recommend for stitching? 

AutoPano
PTGui
Microsoft ICE

#### Why does video feed disconnect in the GO app after I open DronePan?

There is a known issue wherein users occasionally experience a video feed disconnection in DJI GO app when switching between third party apps and DJI GO. We are working with DJI to address the issue. Until we figure out a permanent solution, we recommend following these steps to avoid video feed disconnection:
1. Fly to the Pano Point
2. Close DJI Go App with normal Home button
3. Open DronePan
4. Shoot your Pano
5. Double Tap Home Button
6. Close DronePan Completely
7. Switch to DJI Go

#### What firmware should I install on Inspire / P3 to use DronePan?

For DronePan to function properly your drone needs to be on the latest firmware

#### DronePan will not connect to my device?

Before using DronePan for the first time, you need to connect your device to wifi so that your device can register with DJI’s servers.

#### How can I share my DronePan to the web?

You have a few options:
add it to your site by uploading the sitched .jpg .swf .js and .htm output files
send us a DropBox folder containing files mentioned in above, and we’ll reply with a link
create an account at one of the following: 360cities.net, round.me, Holobuilder.com

#### Can I shoot HDR / bracketing with DronePan?

DronePan does not yet support HDR / bracketing. We’ve had a lot of requests for this and we’re investigating how to incorporate it in a future release.

#### Is DronePan the most amazing app ever built for drones?

We like it :)

#### Is DronePan available on android?

Not currently, but we’re working on it.

#### Which products are compatible with DronePan?

Phantom 3, Phantom 4, Inspire 1, Inspire X5, Osmo

#### What are the best camera settings while taking a DronePan?

Although ideal settings will vary based on conditions, manual exposure is a MUST, and we also recommend locking the white balance.

#### What is error code 209 when DronePan tells me to move my switch to F position?

DronePan relies on the flight mode switch to operate. When in Yaw mode the switch must be in the F position to let DronePan control your aircraft. If you see error code 209 there’s a good chance you’ll need to enable multiple flight modes in the DJI GO app. Just toggle into GO and flip your switch a few times. You will be prompted to enable multiple flight modes. Click OK and then switch back to DronePan. You should now be able to capture your panorama. NOTE: this should be done while on the ground.

#### I shot multiple DronePans during the same flight, and I’m having trouble delineating between the panos?

We've run into this issue ourselves in testing, and it is exacerbated by the vertical columns as it isn't quite as easy to quickly identify the variance from one pano to the next. Unfortunately, at the moment the DJI SDK does not allow us to access the memory card so haven't found a way to folder or rename from one pano to the next. 
Our personal tricks include: 
1) looking at the GPS data in the EXIF data, so if you shoot from slightly different locations GPS can be used to delineate. 
2) glance at the time stamps in hopes of identifying any sizable window between panos.

Of course these are not reliable long term solutions and we will continue investigating a pano ID method.

#### I’m testing DronePan on the bench and it is only moving the gimbal up and down? 

DronePan currently only supports aircraft yaw method. Due to a newly discovered bug in the SDK we were required to temporarily remove gimbal method until we can sort through the SDK bug.

#### DronePan did something weird - how do I report / diagnose the issue?

Please click setting button in the top right > copy log in the bottom left > paste log in pastebin > share log in the FB group.

#### There are holes or gaps in my final stitch - what is causing this?

Beware that stitching software often has issues establishing control points if you shoot over smooth water or clear blue skies. 
In the first 10 months of DronePan we had a missed shot bug where aircraft would occasionally ignore the commands for gimbal movement or yaw given by the app, but that bug is mostly dead now due to extensive retry logic. However it is definitely possible the missed shot SDK bug will still occur occasionally. We are constantly optimizing the app to prevent this.
