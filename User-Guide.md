#  Camera Calibration
In TTGA, we use camera calibration to find the best approximation of lens distortion parameters, which allows us to undistort the camera feeds.<br>
We're not actually using the intrinsic camera matrix found by the calibration to transform coordinates, we simply use perspective warping for both camera and projector.<br>
### Add a camera
The first thing you need to do, is to add your main top camera. <br>
In the top left corner of the interface, you'll find a tab widget listing the cameras, projectors and zones.
To add a camera, simply select the "Cameras" tab and press "Add".<br><br>
<img width="479" height="422" alt="image" src="https://github.com/user-attachments/assets/3905b0c8-9e34-410c-8a20-e9f8bef55649" /><br><br>
In the "Add Camera" dialog, select your camera and give it a recognizable name, then press continue.<br><br>
<img width="502" height="190" alt="image" src="https://github.com/user-attachments/assets/f26fa0fe-a8ab-4384-927f-d58ab2f4f0a9" /><br><br>
The viewport in the middle shows the selected cameras (split screen when multiple cameras are selected).<br>
### Adjust camera settings<br>
While the camera is selected, adjust the camera settings in the "Camera Settings" tab of the left side widget.<br>
Unless you have framerate issue, select YUY2 for better quality (note that some resolutions might switch automatically to MJPG).<br>
Note that once calibrated, you will not be able to change "Resolution", "Focus" and "Zoom" parameters.<br>
Your goal here is to get the clearest image as possible.<br>
Note that higher resolutions might lower your detection rate once in game, so calibrating the same camera at different resolution and test them later is a great idea.<br>
These are the settings I usually start with:<br><br>
<img width="803" height="474" alt="image" src="https://github.com/user-attachments/assets/e846cc95-e273-4dbc-87c1-ce63e3aa9295" /><br><br>
You can zoom in the viewport using the mouse wheel and middle click drag to move.<br>
You'll be able to test the MicroQR detection later and adjust settings for best results, for now this should be okay.<br>
### Calibration<br>
In the "Calibration" tab, we'll need to capture 3 images of a checkerboard in order to calibrate: top view, front view and side view.<br>
For the checkerboard, you should print the one from the [google drive](https://drive.google.com/drive/folders/1DJvlq9WAmmEEuNAgDuJHA60bm_lzKuBN?usp=drive_link).<br>
I taped it on an old glass cutting board, it's a bit heavy but it won't bend.<br>
If you take a different one, you'll need to change the amount of squares in it.<br><br>
<img height="474" alt="image" src="https://github.com/user-attachments/assets/c3ae7a06-ab4c-4c15-90f7-90f47705e035" /><br><br>
For the 3 calibration images, I suggest putting down the checkerboard on the table and taking your webcam in your hand, it's a bit easier, but you can also keep your webcam mounted and move the checkerboard in front.<br>
For each image, try to fill the frame as much as possible and use different areas of the frame.<br>
You can set a "Frame Capture Delay" if it helps you.<br>
You'll only have to do this once per camera and per resolution, so it's worth doing it properly.<br>
Once you're ready to capture the image, press the corresponding view button.<br>
If the checkboard isn't found, a message will appear and if all is well, the button will have the image as icon. <br><br>
<img width="335" height="401" alt="image" src="https://github.com/user-attachments/assets/b976f66e-97e4-4869-89f1-6f13c376965b" /><br><br>
Look at the "Mean Reprojection Error", this number should be as small as possible while the checkboard covers as much as possible.<br><br>
<img width="333" height="164" alt="image" src="https://github.com/user-attachments/assets/49d83736-85f7-4a4d-8d68-436455cd64e5" /><br><br>
Try to "Uncalibrate", recapture a view and recalibrate.<br>
Here are the values I got for different resolutions with a few tries, nothing crazy:
* 1920x1080: 0.00838
* 2560x1440: 0.01294
* 3840x2160: 0.03110

Whenever you have a good calibration, don't hesitate to save by pressing the "Save" button in the top left "Cameras" tab.<br>
When saving, make sure to use a meaningful name like: {CameraName}_{Resolution}.
When your camera is calibrated, the image will be automatically undistorted.<br>
You can load a camera by using the "Load" button in the top left "Cameras" tab.

#  Projector
### Add a projector
To add a projector, select the "Projectors" tab in the top left corner and press "Add".<br>
The only parameter that exist for a projector, besides its name, is its resolution.<br><br>
<img width="358" height="296" alt="image" src="https://github.com/user-attachments/assets/0a547d7c-ef3d-44b7-ab78-eb38920e4678" /><br>
<img width="207" height="138" alt="image" src="https://github.com/user-attachments/assets/c248a2be-e07d-4a3c-b2d1-c953dae4cb75" /><br><br>
Each projector has an associated window and don't need to be selected. <br><br>
<img width="642" height="392" alt="image" src="https://github.com/user-attachments/assets/e3810c72-e93e-4ff8-b8c3-22db3cc5d97e" /><br><br>
Turn your projector on and in your _Window > System > Display_ settings:
* Make sure the display matches its resolution
* Use the "Extend desktop to this display"
* Move the display somewhere logical, like beyond your leftmost or rightmost display.

<img width="858" height="301" alt="image" src="https://github.com/user-attachments/assets/2631e293-c41c-4c4c-bd8d-c8b4bcdfc626" /><br><br>
Now move the projector window to the display screen space, you should see it appear both on your table and in the viewport through the camera.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/bff421b7-e705-4558-bcfe-8f67ab9dab42" /><br><br>
With the projector window still in focus, press the **F** key to make it full screen.<br>
There's a border along the edges, verify the your play area fits inside.<br>
At this point, you can adjust the focus on the physical projector to make sure it's properly setup. <br>
The most convenient play area I found was a 34" x 22" zone, because you can use a common 36" x 24" mat with 1" grid to calibrate it.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/09fe21a8-36f1-43c4-af7e-d0fdf06e30c9" /><br><br>
Save your projector.

# Zone
A zone is an area which a game uses to analyze (camera) and/or display (projector).<br>
### Add a zone
To add a zone, select the "Zones" tab in the top left corner, press the "Add" button and give it a name.<br><br>
<img width="354" height="322" alt="image" src="https://github.com/user-attachments/assets/e24c289a-0705-495a-b171-d8fbe4e4063c" /><br>
<img width="202" height="108" alt="image" src="https://github.com/user-attachments/assets/9c0381e1-6328-4720-87da-bcb789925db8" /><br><br>
### Zone properties
When you select a zone, its zone properties will be shown in the "Zone Settings" tab at the top of the ttga window.<br><br>
<img width="846" height="306" alt="image" src="https://github.com/user-attachments/assets/c570d889-80a9-49d3-b3e5-101ca8cec5c2" /><br><br>
A zone is a rectangular in-game area defined by its real world dimensions and resolution.<br>
When choosing the amount of pixels per unit, try to match your projector's resolution.<br>
For example, projector height is 720px and zone height is 22in, so I should put around 720px/22in = 33px/in.<br>

### Zone calibration
Calibrating a zone, consists of calculating the mapping between game coordinates and camera/projector coordinates.<br>
Not all zones require both camera and projector mapping, but this "Table" zone should.<br>
Check "Enable camera mapping" and "Enable projector mapping".<br>
If you have more than one camera or projector, make sure to select the desired one in the corresponding mapping box.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/d5473b5e-957a-48cc-9d51-0ea596db143b" /><br><br>
Once the mappings are enabled, you'll see the rectangles with colored corners appear in the viewport (projector through camera).<br>
First, click and drag all four camera mapping corners on the mat intersection (first inside intersections) to make the rectangle 34" x 22".<br>
The four corners in order are:
1. P0 ~ Top-Left ~ Cyan
2. P1 ~ Top-Right ~ Magenta
3. P2 ~ Bottom-Right ~ Yellow
4. P3 ~ Bottom-Left ~ White

The trick is to zoom using the mouse wheel, click drag the corners as best you can, then use the mouse wheel on the spin boxes (numbers) for refinement.<br>
Try to place the rectangle edges in the middle of the mat's lines.<br><br>
<img width="468" height="457" alt="image" src="https://github.com/user-attachments/assets/ec2f4928-2e8f-421a-8b98-bbc136deb826" /><br><br>
Next, quickly place all projector's corners on top of their equivalent camera corners.<br>
You should see the projector corner circles and your mouse cursor through the camera in the viewport.<br><br>
<img height="457" alt="image" src="https://github.com/user-attachments/assets/a5c82862-d5d0-4a83-85cc-37865d89a59a" /><br><br>
You can temporarily bring the saturation back to normal to see the colors better.<br>
There's no need to try to be perfect at this point, we'll use a test game to refine the projector mapping coordinates.<br>
Press the "Calibrate" button in the top right corner of the "Zone Settings" tab.<br>
Let's start the "Calibration Precision" test game by selecting the "Game" menu at the top and clicking on "Load Game..."<br><br>
<img width="251" height="132" alt="image" src="https://github.com/user-attachments/assets/bf0866c9-a7eb-4181-909d-a69649127b3c" /><br>
<img width="510" height="183" alt="image" src="https://github.com/user-attachments/assets/6f9128e4-fce0-4b0f-870b-6eb0c72de823" /><br><br>
First thing we have to do when loading a game, is to select the zones that will be used in the "Zones" tab.<br>
In this case, we'll link the "Play Area" of the game to "Table" and press the "Validate Zone Mapping" button at the bottom.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/c05147f1-5927-40da-b42e-6e30f601dede" /><br><br>
Go back to the "Main" to of the game, press "Start Game", close all the lights in the room and put the gain of the camera to its maximum.<br>
Alternatively, you can flip the mat on its white side, unless you have another zone to calibrate, we don't really need the grid anymore.
You should see something similar to this in the viewport.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/0ffb2d6f-8fc4-4dbe-a8ec-0b747a9039b1" /><br><br>
Camera lines appear in green and projector lines in white.<br>
The goal is to get the white lines inside the green line as much as possible by changing the projector mapping coordinates values.<br>
This test game is special, because it allows you to change the projector mapping coordinates even though the corners are locked.<br>
Each time to change a point value, it recalibrates the mapping.<br>
I like to try to make the corners good, then the mid points and center.<br>
Try to minimize the error globally.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/537e039c-2a9c-4222-9d87-e69e3260ba24" /><br><br>
Once you're satisfied, save your "table" zone using the "Save" button of the "Zones" tab in the top left corner of the TTGA window.<br>
Press the "Stop Game", then _Game > Unload Game_.<br>
Turn the lights back on.

# Master Configuration
So far, we have a calibrated camera, a projector, a calibrated zone (camera + projector) and it would be nice to package all this together.<br>
The master configuration is a file we can save and load that contains all of that, so no need to load camera, then projector, then zone.<br>
It will also save settings for speech recognition, narrator and refresh rates.<br>
But before doing this, let's make sure the camera settings are tweaked to work with MicroQR detection.
### MicroQR detection test 
_Game > Load Game..._, but this time select "QR Detection".<br><br>
<img width="501" height="120" alt="image" src="https://github.com/user-attachments/assets/e017fe47-be91-40a9-bc1c-d623a791613e" /><br><br>
Select "Table" for "Play Area" in the "Zones" tab.<br>
In the "Main" tab, press "Start Game".<br>
If you put some MicroQR code in the zone, you should see a green circle around it.<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/5151b5b6-08dc-4b76-815f-235438f58c85" /><br><br>
If you have some issues detecting in certain regions, try to play with "Brightness", "Contrast" and "Sharpness".<br>

### Speech Recognition
Speech recognition is also a big part of TTGA and for that, we are using Vosk which is free and has offline models.<br>
We want a model that is fast and good enough for what we need it to understand.<br>
The 2 models I'm using right now are:
* vosk-model-small-en-us-0.15 (faster)
* vosk-model-en-us-0.22-lgraph (more accurate)

Simply select which audio input device you want to use and say something.<br>
The "Partial" text is real time, while "Final" is a little bit more refined once you stop talking.<br>
TTGA uses the "Final" text as event.<br><br>
<img width="677" height="187" alt="image" src="https://github.com/user-attachments/assets/e21be45d-274a-4382-9425-541d586adde8" /><br><br>

Because there will be words in games that don't exist in the English vocabulary, TTGA will often have a list of phonetically similar words or groups of words that it will compare to.<br>
The "Similarity Threshold" ranges from 0.0 (completely different) to 1.0 (identical) and is the minimum distance 2 words or groups of words must at least have to be considered similar.<br>
For example: "winter guard riffle corps" and "when the guard riffle core" have a similarity of 0.7689.<br>
You can test different models with a set of strings for similarity by executing `python tests\test_speech_recognition_integration.py`<br><br>
<img height="480" alt="image" src="https://github.com/user-attachments/assets/4fa2df53-5637-4e38-bf51-0d635450ab41" />

### Narrator
The narrator is the voice of TTGA you can choose that voice.<br>
Piper is a fast, local and private neural text-to-speech system.<br>
You can download voices and use them for your narrator.<br>
In the "Narrator" tab, select a voice model.<br>
You can test the voice by pressing the "Test" button next to the "Voice" volume.<br><br>
<img width="1021" height="281" alt="image" src="https://github.com/user-attachments/assets/319e7596-618b-4c02-85f2-3de2ded4c7de" /><br><br>
At the moment, you cannot select a different output device than the one currently set in windows.<br>
There are 3 channels in TTGA and you can control the volume of each one: voice, effect, music.<br>

### Refresh Rates
In the "Advanced" tab, you can set the viewports, projectors and MicroQR detection refresh rates.<br>
Tweak those for a smoother experience.

### Saving the Master Configuration
Finally, to save all these settings, go to _File > Save Master Configuration_ and give it a meaningful filename.<br>
Next time you open TTGA, you can load this configuration and load your game right away.



























