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
<img width="776" height="399" alt="image" src="https://github.com/user-attachments/assets/ecf205c5-35f0-40c7-8f2d-a3e3825326e3" /><br><br>
You can zoom in the viewport using the mouse wheel and middle click drag to move.<br>
You'll be able to test the MicroQR detection later and adjust settings for best results, for now this should be okay.<br>
### Calibration:<br>
In the "Calibration" tab, we'll need to capture 3 pictures of a checkerboard in order to calibrate: top view, front view and side view.<br>
For the checkerboard, you should print the one from the [google drive](https://drive.google.com/drive/folders/1DJvlq9WAmmEEuNAgDuJHA60bm_lzKuBN?usp=drive_link).
I taped it on a glass cutting board, it's a bit heavy but it's very straight.<br><br>





