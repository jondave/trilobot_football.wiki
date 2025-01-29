From [LCASTOR](https://lcastor.blogs.lincoln.ac.uk/)

## The Trilobot Robot
- Differential (skid/tank steer) drive robot, one motor on each side.
- Ultrasonic sensor on the front for distance sensing.
- RGB camera on the front.
- LED lights on the underside.

## Connecting to the Robot
- SSH, open a CMD terminal and enter `ssh pi@trilo-XX` where XX is the number of the trilobot (look underneath).
- If you get the message - enter yes.
```
The authenticity of host 'trilo-XX (XX.XX.X.XX)' can't be established.
ED25519 key fingerprint is SHA256:1aswUc1chntI6vT6qnniEQS3xfmLTVYARnIefoVu1Gk.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
- Password is `Name1234`.
- You are now connected to the trilobot.
- You can also use VS code to connect to the trilbot follow these [instructions](https://github.com/jondave/trilobot_football/wiki/Visual-Studio-Code-Remote-Access).

## Running Python Scripts
- The script runs a flask web app with a camera view and buttons to move the robot and colour detection.
- - Once connected navigate to the trilobot football folder.
- `cd trilobot_football`
- First, get the latest code from Git Hub, run `git pull`.
- Then navigate to `cd scripts/football`.
- Running the Flask web app `python app.py`
- In a web browser go to the URL `http://trilo-XX:5000`

The web page should look like this.

![image](https://github.com/user-attachments/assets/4ea786d0-6a59-4ef5-bd18-11b2473680c9)

## Moving the Robot
- Press the up, down, left, right and stop buttons on the screen.
- Or using the WASDX keys on the keyboard, W == forward, A == left, S == backward, D == right and X and SPACE == stop.
- Speed slider adjusts the speed.

## Colour Detection
- The two camera buttons on the web page enable and disable the colour detection they overlay a red and green mask on the camera image for the colour that is detected.
- Move the sliders for the colour values and the masks will change.

## Colour Following
- The football and goal buttons on the web page enable and disable the colour following the robot will only follow one at once and follow the largest overlay set by the colour sliders.
- NOTE: there is a slight buy where you need to press the football button and then the corresponding camera button for this to work.

## HSV Colour Values
- The colour values are in HSV values.
- Instead of red, green and blue the values are hue, saturation and value.
- Hue (0 - 179) - Colour (Red, Green...)
- Saturation (0 - 255) - How grey/dull the colour is.
- Value (0 - 255) - Brightness

![image](https://github.com/user-attachments/assets/98b48e4f-f5ac-4972-a5f3-f27c5822b959)

## Ultrasonic Distance Sensor
- The robot has an ultrasonic distance sensor on the front.
- The code to get the distance is - `distance = self.tbot.read_distance(timeout=25, samples=3)`
- Distance is in CM.

![image](https://github.com/user-attachments/assets/a5b3b7c3-8f8d-4075-b0e8-8cf59ecdfa52)

## Custom Code
To run your own custom code put the code in the `custom_code` function and when the custom code button is pressed the function will run.
To edit the Python file [connect to the robot using VS code](https://github.com/jondave/trilobot_football/wiki/Visual-Studio-Code-Remote-Access) or use nano.

```
def custom_code(self):
   ##### Add custom code in the function, when the custom code button is pressed this function will run
   print("custom_code running")
```

## Competition - Three/Four Rounds
1. Robot penalty shootout - teleop (manual) round.
- Best of five shots.

2. Penalty shootout - colour detection round. 
- The ball has one colour.
- The goal has one colour.

3. Possession - colour detection round
- 3/4 robots one colour ball.
- How long can you keep the ball. 

4. Extra Custom code round – 2 a side football or make it do something cool.
- The ball has one colour.
- The goal has one colour.

### Points 
- 1 point for scoring a goal.
- Possession round
- 5 points for most time
- 3 points for 2nd 
- 2 points for 3rd