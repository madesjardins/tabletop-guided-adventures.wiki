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
Your goal here is to get the clearest image with as less noise as possible.<br>
You should test with a MicroQR sheet, as this is the the most important thing we track.<br>




