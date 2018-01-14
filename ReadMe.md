•	a report/wiki/readme. This should describe what you have achieved (against the objectives set), why and how you resolved (or attempted to resolve) key issues. It should also identify and acknowledge any sources for code that you have used and how they have been incorporated/adapted. This COULD be part of the documentation (eg the readme) supporting the repository.

General Notes: 
* I attempted to dynamically create a light threshold value on setup, however I found due to different light conditions throughout the maze, using a dynamic threshold didn't work as well as having a default value.  Even with a default value for the Light Threshold there is still occasionally situations where the Zumo will not recognise a wall.  
* A GUI has been created 

Task 1:The Zumo successfully navigates down a corridor, when the user presses W.  Furthermore the Zumo will turn 90 degrees with A & D respectively. Additionally pressing S stops the Zumo from moving. Communication can be done via the XBee's and messages are logged in a GUI using the G4P library.  

Task 2:The Zumo automatically keeps within the corridor.  When the Zumo hits an edge, it will calculate how many sensors are over the wall, and correct its direction in proportion to that.  (More sensors hitting the wall will cause the Zumo to make a bigger turn to keep straight).  This means that while travelling down a strait corridor its direction becomes more accurate over time as the Zumo hits walls. When the Zumo reaches the end of the corridor the Zumo stops. While driving, if the Zumo's US sensor recognizes a danger (an object) in the way of the Zumo, the zumo will stop moving and tell the user an object has been detected in the path of the Zumo.  
 
Task 3:The Zumo recognised it has reached the end of the corridor when most of the sensors are on top of a wall.  I have found this to be the most practical solution as it relies on the angle of incident with the wall on whether the wall is on the side or in front of the zumo and thus needs to stop.  Turning can be accomplished by using the A and D keys to turn the Zumo 90 degrees clockwise and anti clockwise respectively.  Once a turn is complete, pressing w will order the Zumo to precede forwards as in Task 2.  

Task 4: Pressing S while the Zumo is moving, with issue a HALT command, stopping the robot in its place.  This allows for new orders to be issued to the robot, such as a room explore command.  Room explore commands are issues with Q and E for left and right respectively.  When a Room Explore command is issued the Zumo turns 90 degrees, then drives forwards till it hits a wall, then reverses half the distance it covered.  This has been included to ideally position the robot in the centre of the room.  

Task 4a: A room number is issued to each new room the Zumo explores and also tells the user whether the room is on the right or left. The Zumo will begin scanning once it is in position, and rotate around on the spot scanning the whole room.  At the end if any objects have been detected the Zumo will send a message to the GUI saying there is a object in the room and also provide the rooms number.  Once the scan is complete the controller can navigate the Zumo back to the corridor and re-issue 

Task 4b:Not attempted

Task 4c:Small attempt.  The robot recognises when it reaches the end of a sub corridor and is able to navigate direction back to the start of the sub corridor.  

Task 5: Not attempted
