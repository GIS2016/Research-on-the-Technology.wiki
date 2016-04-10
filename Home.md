Welcome to the Research-on-the-Technology wiki!
Technology in Sensors
Visual detection (Pinker, 1998)
-	A third of the human brain is involved in processing visual information
-	The retina of human’s eyes which contains rod cells is sensitive to light and insensitive to colour
-	Robot’s retina = pixels which stores the level of light intensity at a specific point in the image; each pixel can be recorded from 0 (black) to 63 (white) occupying 4 bits of computer memory
-	A single image of equivalent size to the human retina requires 60MB
-	Real-time vision processing: lower resolution than the human eye (a pixel grid of less than 1MB per frame)
*big difference between robot’s pixel arrays and retina’s light intensity signals
 
-	Similarities to human eyes: 
1.	generate huge amounts of information in real-time
2.	provide only 2D images
3.	the information from the eye and camera doesn’t tell the brain how to segment the world into different objects
Robot’s vision system
-	begin processing the data from a camera image
-	locate places with sharp changes in image intensity (mostly the edges of objects)
-	edge-detecting program over the pixel image: compare the intensity values of neighbouring pixels, used in the early processing stage (not able to provide a robust method for segmenting the visual world)
 
-	Stereo algorithms: a computer programs to calculate depth from two matched camera images; stereo vision system: compare the slightly different images obtained from two nearby locations
 
-	Top-down information to help the process of image interpretation; e.g. a face template (own knowledge) inside a robot for matching human faces with the visual scene
Technology
-	Uncalibrated visual servo: using a depth-independent interaction matrix for image-based dynamic control (Liu, 2006)
-	Vision system + CAD model for reliable tracking, minimal calibration
-	Cortex Recognition software: a collection of patented visual recognition algorithms to recognise objects; mimic human visual process based on learning (human cognitive ability)
Touch 
-	Haptic technology 
-	Tactile sensors: sense a diversity of object’s properties (e.g. texture, hardness, shape) via direct physical contact (e.g. sliding, squeezing, pushing, tapping) for object recognition tasks
-	Further reference: tactile sensing arrays for humanoid robots http://www.robotcub.org/misc/papers/07_Dahiya_Valle_Metta_Lorenzelli_RSS.pdf
 
Source: Dahiya, 2010
-	Tactile sensor technologies: (Uriel, 2015)
1.	Capacitive sensors: high sensitivity, long-term drift stability, low temperature sensitivity, low power consumption
2.	Piezoresistive sensors: wide dynamic range, durability, good overload tolerance, low cost, small sizes 
3.	Magnetic sensors: high sensitivity, wide dynamic range, very low hysteresis, linear response, robustness
4.	Binary sensors: contact switches which permits on/off events
5.	Piezoelectric sensors: sensitivity, high frequency response
-	Force sensor: reliable control during object detection and manipulation
Example:
Hearing 
-	Signal-analysing software to aid the discrimination of human speech
-	Speech recognition 
Social Movement 
-	Gaze control
-	Hand-eye coordination 
Emotion
-	Driven by the programmes written in the robot
-	E.g. Kimset (a MIT robot)’s mood will change to angry when someone too close to invade its personal space
Examples
-	Kinect sensors (2010): motion sensing input devices by Microsoft for Xbox
-	PrimeSense sensors in humanoid robotics
-	Domo (new humanoid robot platform): sensorimotor experiences (attached in the reference list)


References:
1.	Pinker, S. (1998). How the Mind Works. London: Penguin. Location 185 (P). Chapter 1.
2.	Fellous, J. M. (2004). From human emotions to robot emotions. 2004 AAAI Spring Sympoium. Menlo Park, CA: AAAI Press. Pp. 37-47. 
3.	Liu, Y. H. (2006). Uncalibrated visual servoving of robots using a depth-independent interaction matrix. IEEE Transactions on Robotics. Volume: 22, Issue: 4. Pp. 904-817. ISSN: 1552-3098
4.	Tanya, M. A. (June 25, 2015). Intelligent Robots: A Feast for the Senses. Robotic Industries Association. Retrieved from http://www.robotics.org/content-detail.cfm/Industrial-Robotics-Industry-Insights/Intelligent-Robots-A-Feast-for-the-Senses/content_id/5530 
5.	Dahiya, R. S., Metta, G., Valle, M. and Sandini, G. (2010). Tactile sensing from humans to humanoids. Robotics, IEEE Transactions on, 26 (1): 1-20.
6.	Uriel, M. H. (2015). Tactile Sensors. Scholarpedia, 10 (4): 32398. Retrieved from http://www.scholarpedia.org/article/Tactile_Sensors
7.	Aaron, E. G. and Jeff, W. (2004). Domo: A Force Sensing Humanoid Robot for Manipulation Research. International Journal of Humanoid Robotics. Retrieved from http://people.csail.mit.edu/edsinger/doc/humanoids04.pdf 
