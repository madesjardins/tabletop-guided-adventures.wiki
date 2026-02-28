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
### Adjust camera settings:<br>
While the camera is selected, adjust the camera settings in the "Camera Settings" tab of the left side widget.<br>
Unless you have framerate issue, select YUY2 for better quality (note that some resolutions might switch automatically to MJPG).<br>
Note that once calibrated, you will not be able to change "Resolution", "Focus" and "Zoom" parameters.<br>
Your goal here is to get the clearest image as possible.<br>
Note that higher resolutions might lower your detection rate once in game, so calibrating the same camera at different resolution and test them later is a great idea.<br>
These are the settings I usually start with:<br><br>
<img width="803" height="474" alt="image" src="https://github.com/user-attachments/assets/e846cc95-e273-4dbc-87c1-ce63e3aa9295" /><br><br>
You can zoom in the viewport using the mouse wheel and middle click drag to move.<br>
You'll be able to test the MicroQR detection later and adjust settings for best results, for now this should be okay.<br>
### Calibration:<br>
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

Whenever you have a good calibration, don't hesitate to save by pressing the "Save" button in the top left "Cameras" tab.






