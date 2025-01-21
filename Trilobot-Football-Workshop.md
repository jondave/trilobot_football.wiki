## The Trilobot Robot
- Differential (skid/tank steer) drive robot, one motor on each side.
- Ultrasonic sensor on the front for distance sensing.
- RGB camera on the front.
- LED lights on the underside.

## Python Code
- Flask app that serves a webpage.
- Cmaera view
- Buttons to drive the robot and more important to STOP the robot.
- Buttons to activate the camera detection and football following mode.
- Sliders to change the colour values of the colour detection.

## Connecting to the Robot
- SSH, open a CMD terminal and enter `ssh pi@trilo-XX` when XX is the number of the trilobot (look underneath).
- If you get the message - enter yes.
```
The authenticity of host 'trilo-XX (XX.XX.X.XX)' can't be established.
ED25519 key fingerprint is SHA256:1aswUc1chntI6vT6qnniEQS3xfmLTVYARnIefoVu1Gk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
- Password is `Name1234`.
- You are now connected to the trilobot.

## Running python scripts
- Once connected navigate to the trilobot football folder.
- `cd trilobot_football/scripts`
- Running the Flask web app `python app.py`
- In a web browser go to the URL `http://trilo-XX:5000`

## Moving the Robot
- Press the up, down, left, right and stop buttons on the screen.
- Or using the AWSDX keys, W == forward, A == left, D == right, S == backward and X == stop
- Speed slider adjusts the speed.

## HSV Colour Values
- The colour values are in HSV values.
- Instead of red, green, blue the values are hue, saturation and value.

![image](https://github.com/user-attachments/assets/93934b46-d45f-46d5-bf2a-b4b22e45713f)

## Competition
- Robot penalty shootout is the best of five shots.
- The ball has one colour.
- The goal has one colour.