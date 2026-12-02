# ZMROBO 3.0 Tutorials (English)

*Last updated 2 December 2026.*

> **Unofficial.** This is a community translation, not affiliated with or endorsed by ZMROBO (中鸣机器人). All product names and the original manual belong to ZMROBO.

These lessons teach you to program ZMROBO robots with the ZMROBO 3.0 block editor. They are an English translation of the official Chinese manual, the [Zmrobo3软件帮助手册](https://www.yuque.com/zmrobo/zmrobo3), rewritten as step-by-step lessons for students.

**You will need:**

- A computer with the editor. Use the web version at [zmrobo.net/scratch3](https://www.zmrobo.net/scratch3/) or install the desktop app (Lesson 2).
- A ZMROBO controller (also called the RCU) and its USB cable.
- Any motors, sensors or lights for your kit.

**How to use them:** Do Lessons 1–7 in order. After that, use the Block reference to look up what any block does. If something goes wrong, check the FAQ near the end.

The original manual has screenshots for most steps. Open the matching Chinese page (linked in each lesson) if you want to see a picture.

## Lesson 1 – Meet ZMROBO 3.0

ZMROBO 3.0 is a block-based programming app made by ZMROBO (中鸣机器人). It has hundreds of blocks that you snap together to program all kinds of robots.

It looks and works a lot like Scratch, so if you have used Scratch before you already know the basics. You can also switch to Python (or C) code with one click, which is a great next step once blocks feel easy.

There are two versions:

| Version | How it runs | Where to get it |
| --- | --- | --- |
| Web | In your browser, nothing to install | [zmrobo.net/scratch3](https://www.zmrobo.net/scratch3/) (Chinese site: [edu.zmrobo.com/scratch3](https://edu.zmrobo.com/scratch3/)) |
| Desktop (PC) | Installed on Windows | [zmrobo.net/resource](https://www.zmrobo.net/resource) (Chinese site: [zmrobo.com/support/downloads](https://www.zmrobo.com/support/downloads/)) |

Original page: [软件概述](https://www.yuque.com/zmrobo/zmrobo3/describe)

## Lesson 2 – Download and install

**Desktop version (Windows)**

1. Go to the ZMROBO downloads page: [zmrobo.net/resource](https://www.zmrobo.net/resource) and find **ZMROBO-3.0**.
2. Download the installer.
3. Double-click the installer and follow the prompts until it finishes.

**Web version**

1. Open [zmrobo.net/scratch3](https://www.zmrobo.net/scratch3/) in your browser.
2. Wait. The first time it loads it can take quite a while, so be patient.

Original page: [下载安装](https://www.yuque.com/zmrobo/zmrobo3/install)

## Lesson 3 – Quick start: how blocks fit together

Lessons 3–7 are a quick start: a few short projects so you get a feel for block programming. If you already code, skip ahead to the Block reference.

Every block has a shape, and the shape tells you where it can go.

| Shape | Type | What it does |
| --- | --- | --- |
| Rounded top | **Start (hat) block** | Starts a program. Nothing snaps on top of it, and every other block must hang underneath one to run. |
| Rectangle with a notch on top and a bump underneath | **Command (stack) block** | Does an action. These are the blocks you use most. |
| Oval | **Value (reporter) block** | Stands for a number or text. It can't be used alone; drop it into a matching slot. |
| Hexagon (pointed ends) | **True/false (boolean) block** | Answers a yes/no question: true or false. Also goes into a slot. |
| Sideways “C” or “E” shape with a gap inside | **Control (C) block** | Wraps other blocks to repeat them or choose whether they run. |

### Blocking vs non-blocking blocks

Some blocks make the program **wait** until they finish. Others start something and let the program carry straight on.

- **Non-blocking** blocks usually have “**Set**” in their name. Example: with *Set motor* the motor starts spinning and the light turns on straight away.
- **Blocking** blocks usually have “**Wait**” in their name. Example: with a *Wait* motor block, the light only turns on after the motor has turned 3600°.

Try it: build both versions and watch the difference.

Original pages: [快速入门](https://www.yuque.com/zmrobo/zmrobo3/start), [模块类型](https://www.yuque.com/zmrobo/zmrobo3/bwh32w)

## Lesson 4 – Your first robot program

You will write a program, send it to the controller, and run it.

1. **Connect the controller.** Plug the controller into the computer with the USB cable. On the controller's screen, tap **Download Program** (下载程序). A new drive named after the controller appears on the computer. The first time, this can take 1–3 minutes.
2. **Choose your controller type** (first time only). Click the robot icon in the bottom-right corner of the editor and pick your controller model. Each controller has its own blocks, so always do this before you start coding.
3. **Write the program.** Drag blocks into the coding area. Your program **must start with the “RCU task 1” block** from the RCU (Controller) category.
4. **Download the program.** Click the **Download** (green down-arrow) button in the toolbar.
5. **Run it.** On the controller, tap **Run xx** (运行xx), where xx is your program.

**What is download mode?** When you tap Download Program, the controller acts like a USB stick. The editor copies your program file onto it, just like copying a file to a USB drive.

**If it doesn't work:**

- *Download failed* → check the controller is in download mode (tap **Download Program** on its screen).
- *Program runs but does the wrong thing* → check the ports match. If your block says port **P1**, the sensor must be plugged into **P1**.

Original page: [硬件编程](https://www.yuque.com/zmrobo/zmrobo3/cn7yat)

## Lesson 5 – Programming sprites (characters)

You can also make characters move on the screen, just like in Scratch.

1. Click the **Role** tab at the top left (next to **Robot**).
2. New block categories appear: **Motion**, **Looks**, **Sound** and so on. These control the characters (sprites) on the stage.
3. Build your program, then click the **green flag** to run it.

Try it: make a sprite move 10 steps and say “Hello!” when the green flag is clicked.

Original page: [角色编程](https://www.yuque.com/zmrobo/zmrobo3/nfhif7)

## Lesson 6 – Programming in Python

When blocks feel easy, try typing real code.

**Switch to Python:** click the **Block** menu at the top and choose **Python**. The screen changes to the Python editor, which has four parts:

1. **Coding area** – where you type your program.
2. **Function hints** – as you type, matching functions pop up. Open the right-hand panel to see what each one does.
3. **Shortcut buttons** – run/stop online, download, clear.
4. **Settings menu** – display options.

**Try this program.** It shows “left” or “right” on the screen when you press a controller button. Always start with `import rcu`, or nothing else will work.

```python
import rcu

while True:
    if (rcu.GetLeftButton()):
        rcu.SetDisplayString(1, "left", 0xFFE0, 0x0000)
        rcu.SetWaitForTime((1))
        rcu.SetLCDClear(0x0000)
    if (rcu.GetRightButton()):
        rcu.SetDisplayString(1, "right", 0xFFE0, 0x0000)
        rcu.SetWaitForTime((1))
        rcu.SetLCDClear(0x0000)
```

**Download it** the same way as Lesson 4: tap **Download Program** on the controller, connect, then click **Download**.

**Editing a program without the editor:** tap **Download Program** on the controller, open the controller's drive on your computer, and find your `.py` file. Right-click → **Open with** → any Python editor or Notepad. Change it and save. That's it.

All Python functions are listed in [Python – Functions for ZMROBO RCUs](https://www.yuque.com/zmrobo-en/python).

Original page: [Python编程](https://www.yuque.com/zmrobo/zmrobo3/bs0w0c)

## Lesson 7 – Make a sprite and the robot talk to each other

The robot and the on-screen sprites can work together. The robot can control a Scratch game, or a game can make the robot play sounds. They talk using **broadcast messages**.

**Get ready:** connect the controller, tap **Download Program** on it, then click **Link** in the editor's top menu.

**Project: spin the sprite with the robot's buttons**

1. Click the **Role** tab to program the sprite.
2. Add: *when green flag clicked* → *broadcast “check robot”*.
3. Add two more scripts: *when I receive “message1”* → *turn left 15 degrees*, and *when I receive “message2”* → *turn right 15 degrees*.
4. Click the **Robot** tab to program the robot.
5. Add: *when I receive “check robot”* → *forever* → if the **left button** is pressed, *broadcast “message1”*; if the **right button** is pressed, *broadcast “message2”*.
6. Go back to the **Role** tab and click the **green flag**. Press the robot's buttons and watch the sprite spin.

**How it works:** the sprite is in charge. The green flag starts the sprite, which broadcasts a message to start the robot's program. The robot sends back what happened (a button press) as another message.

Original page: [舞台角色与机器人互动](https://www.yuque.com/zmrobo/zmrobo3/sh4xhu)

## Block reference

Look up any block here. Each table gives the block, what it does, the values it takes or gives back, and the matching Python function (for Lesson 6). Ports: motors plug into **M1–M4**, sensors into **P1–P8**.

### RCU (Controller)

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| RCU task (1) | Start block. Runs the blocks underneath it. | Task 1–8 | `def task1():` |
| Is left button pressed? | Checks the controller's left button. | 1 = pressed, 0 = not | `rcu.GetLeftButton()` |
| Is right button pressed? | Checks the controller's right button. | 1 = pressed, 0 = not | `rcu.GetRightButton()` |
| Get in microphone | How loud it is around the built-in microphone. | 0–4095 (no unit) | `rcu.GetInMic()` |
| Battery voltage | Battery level. | 0–100 (84 = 8.4 V) | `rcu.GetInVotage()` |
| Controller time | Time since the program started. | milliseconds (1000 = 1 s) | `rcu.GetSysTime()` |
| Return controller time to zero | Resets the timer to 0. | – | `rcu.SetSysTime()` |
| Set buzzer (off/on) | Turns the beeper on or off. | Off / On | `rcu.SetInBeep(1)` |
| Set audio frequency ( ) time ( ) | Plays a note for a set time. | Low Do … High Si; double, 1, ½, ¼ or ⅛ beat (1 beat = 1 s) | `rcu.SetInSound(523, 250)` |
| Get data in address ( ) | Reads a stored value. | address 1–156 | `rcu.GetData(1)` |
| Set data ( ) in address ( ) | Stores a value. | address 1–156, value 1–4095 | `rcu.SetData(1, 50)` |

**Try it – sound-controlled robot:** if the microphone reads more than 2000, turn for 1 second; otherwise drive forward.

```python
import rcu

while True:
    if rcu.GetInMic() > 2000:   # loud noise: turn
        rcu.SetMotor(1, 50)
        rcu.SetMotor(2, 0)
        rcu.SetWaitForTime(1)
    else:                        # quiet: go straight
        rcu.SetMotor(1, 50)
        rcu.SetMotor(2, 50)
```

### Motor

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Motor ( ) speed ( ) | Spins a motor. | M1–M4; speed −100 to 100 (0 stops, negative = backwards) | `rcu.SetMotor(1, 50)` |
| Set servo motor ( ) speed ( ) angle ( ) | Turns a motor to an angle, then carries on straight away. | port, speed, degrees | `rcu.SetMotorServo(1, 100, 360)` |
| Wait servo motor ( ) speed ( ) angle ( ) | Turns a motor to an angle and **waits** until it gets there. | port, speed, degrees | `rcu.SetWaitForAngle(1, 100, 90)` |
| Motor ( ) encoder value | How far the motor has turned. | degrees (1 = 1°, can be negative) | `rcu.GetMotorCode(1)` |
| Reset motor ( ) encoder | Sets the turn count back to 0. | port | `rcu.SetMotorCode(1)` |
| Motors ( ) ( ) speed ( ) forward ( ) encoder | Drives straight for a set distance. | left port, right port, speed, 0–100000° | `rcu.SetMotorStraightAngle(1, 2, 50, 720)` |
| Motors ( ) ( ) speed ( ) turn ( ) encoder | Spins on the spot for a set amount. | left, right, speed, degrees | `rcu.SetCarTurn(1, 2, 50, 360)` |
| Motors ( ) ( ) speed ( ) forward | Drives straight. | left, right, speed | `rcu.SetMotorStraight(1, 2, 50)` |
| Motors ( ) ( ) speed ( ) angle ( ) turn | Drives in a curve. | left, right, speed, 0–90 (bigger = sharper) | `rcu.SetMotorStraightTurn(1, 2, 50, 45)` |
| Motor max power M1 ( )% … M4 ( )% | Caps each motor's power, e.g. to even out two motors. Resets when the controller restarts. | 0–100% each (speed 100 at 80% = 80) | `rcu.SetMotorPower(50, 100, 50, 100)` |

**Watch out:**

- *Set* blocks don't wait, so two in a row add up. Set servo M1 +360° then −60° ends up turning 300°.
- The two-motor drive blocks start slowly so both motors stay in step. Don't put them inside a fast loop, or the motors keep restarting and never get going.

**Try it – back and forth:** turn the motor 90° backwards, then 90° forwards, forever.

```python
import rcu

while True:
    rcu.SetWaitForAngle(1, -100, 90)
    rcu.SetWaitForAngle(1, 100, 90)
```

### Sensor

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Colour LED ( ) set to ( ) | Sets the LED module's colour. | P1–P8; red, green, blue, yellow, purple, cyan, white (1–7) | `rcu.Set3CLed(1, 1)` |
| Touch sensor ( ) pressed? | Checks the touch sensor. | 1 = pressed | `rcu.GetTouch(1)` |
| Light sensor ( ) LED ( ) | Turns the light sensor's own lamp on or off. | Off / On | `rcu.SetLightSensorLed(1, 1)` |
| Light sensor ( ) digital value | Is the surface darker than the threshold? | 1 = darker | `rcu.GetLightSensorData(1)` |
| Light sensor ( ) value | How light or dark the surface is. | 0–4095 (darker = smaller) | `rcu.GetLightSensor(1)` |
| Ultrasonic sensor ( ) distance (<) (10) cm | Is something closer (or further) than a distance? | 1 = yes | `rcu.GetUltrasound(1) < 10` |
| Ultrasonic sensor ( ) value | Distance to the nearest object. | 0–180 cm | `rcu.GetUltrasound(1)` |
| Colour sensor ( ) detects ( ) | Does it see this colour? | red, green, blue, yellow, black, white | `rcu.GetColorSensor(1, 1) == 1` |
| Colour sensor ( ) reading ( ) | Reads one part of the colour. | R/G/B 0–100, light 0–1024, hue 0–360, saturation 0–100, brightness 0–255 | `rcu.GetColorSensor(1, 9)` |
| Colour sensor ( ) value | Which colour it sees. | 1–6 = red, green, blue, yellow, black, white | `rcu.GetColorSensor(1, 4)` |

**Try it – don't crash:** back up if something is closer than 20 cm, otherwise go forward.

```python
import rcu

while True:
    if rcu.GetUltrasound(1) < 20:
        rcu.SetMotor(1, -50)
    else:
        rcu.SetMotor(1, 50)
```

### Display (controller screen)

The screen is 240 pixels wide (X: 0–239, left to right) and 320 tall (Y: 0–319, top to bottom). In Python, colours are hex codes: yellow `0xFFE0`, black `0x0000`, red `0xF800`, green `0x07E0`, blue `0x001F`, purple `0xF81F`, cyan `0x07FF`, white `0xFFFF`.

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Screen touched? | Is someone touching the screen? | 1 = yes | `rcu.GetTouchScreen()` |
| Screen touch X | Where across the screen the touch is. | 1–240 (0 = no touch) | `rcu.GetTouchScreenX()` |
| Screen touch Y | Where down the screen the touch is. | 1–320 (0 = no touch) | `rcu.GetTouchScreenY()` |
| LCD clear (colour) | Wipes the screen to one colour. | red, green, blue, yellow, purple, cyan, white, black | `rcu.SetLCDClear(0x0000)` |
| Set font size ( ) | Changes text size. | default, medium, large, extra large, huge (0–4) | `rcu.SetFontSize(1)` |
| Show number ( ) on line ( ) | Shows a number, lined up on the right. | line 1–20 | `rcu.SetDisplayVar(1, 123, 0xFFE0, 0x0000)` |
| Show text ( ) on line ( ) | Shows text, lined up on the left. | line 1–20; up to 20 characters | `rcu.SetDisplayString(1, "hi", 0xFFE0, 0x0000)` |
| Draw picture X Y file scale | Shows a picture saved on the controller. Position is its top-left corner. | JPG or BMP; scale 0 = full, 1 = ½, 2 = ¼, 3 = ⅛ | `rcu.SetDisplayPicture(0, 0, "a1.jpg", 0)` |
| Show number at X Y colour background | Shows a number at an exact spot. | up to 30 digits | `rcu.SetDisplayVarXY(1, 1, 10, 0xFFE0, 0x0000)` |
| Draw dot X Y colour | Draws one pixel. | – | `rcu.SetLCDDot(10, 10, 0xFFE0)` |
| Draw line X Y angle length colour | Draws a line from a point in a direction. | angle 0–360; length in pixels | `rcu.SetLCDLine(20, 20, 135, 5, 0xFFE0)` |
| Draw circle X Y radius colour | Draws a filled circle around a centre point. | radius in pixels | `rcu.SetLCDSolidCircle(120, 160, 15, 0xFFE0)` |
| Draw rectangle X Y width height line colour | Draws an outline box. | width 1–240, height 1–320 | `rcu.SetLCDRectangle2(30, 50, 60, 60, 1, 0xF800)` |
| Draw filled rectangle X Y width height colour | Draws a solid box. | width 1–240, height 1–320 | `rcu.SetLCDFilledRectangle2(0, 0, 50, 50, 0xFFE0)` |

**Tip:** to show Chinese characters from Python, put `# -*- coding: GB2312 -*-` on the first line, or they come out garbled.

**Try it – smiley face:** draw two dots for eyes and two lines for a smile.

```python
import rcu

rcu.SetLCDDot(10, 10, 0xFFE0)
rcu.SetLCDDot(30, 10, 0xFFE0)
rcu.SetLCDLine(20, 20, 135, 5, 0xFFE0)
rcu.SetLCDLine(20, 20, 45, 8, 0xFFE0)
```

### Play (sound)

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Play MP3 folder ( ) file ( ) | Plays a sound file from the controller's audio drive. | folder 01–99, file 01–99; MP3 or WAV | `rcu.SetMp3Play(1, 1)` |
| Pause MP3 | Stops the sound. | – | `rcu.SetMp3Suspend()` |
| Play sound ( ) | Plays a built-in sound, e.g. a cat. | – | `rcu.SetMp3Play(1, 3)` |

Name your own sound files with a number first, e.g. `001Test.mp3`. The built-in sounds are just files in folder 01 on the audio drive. If you delete them, the *Play sound* block stops working.

### Wireless (Bluetooth between controllers)

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Get RCU Bluetooth data | Reads a number sent by another controller. | 0–255 | `rcu.GetBluetoothData()` |
| RCU Bluetooth send data ( ) | Sends a number to another controller. | 0–255 | `rcu.SetBluetoothData(50)` |

### Control

| Block | What it does | Python |
| --- | --- | --- |
| Wait ( ) seconds | Pauses, then carries on. | `rcu.SetWaitForTime(1)` |
| Forever | Repeats the blocks inside forever. | `while True:` |
| Repeat ( ) | Repeats the blocks inside a set number of times (default 10). | `for count in range(10):` |
| If ( ) then | Runs the blocks inside only if the condition is true. | `if …:` |
| If ( ) then … else | Runs one set of blocks if true, the other if false. | `if …: … else: …` |
| Wait until ( ) | Waits until the condition is true. | `while not (…): pass` |
| Repeat until ( ) | Repeats until the condition is true, then moves on. | `while not (…):` |

### Operators

| Block | What it gives back | Python |
| --- | --- | --- |
| ( ) + ( ), ( ) − ( ), ( ) × ( ), ( ) ÷ ( ) | The answer to the sum. | `5 + 5`, `10 - 5`, `5 * 5`, `5 / 5` |
| Pick random ( ) to ( ) | A random number in that range. | `rcu.GetRandom(1, 10)` |
| ( ) > ( ), ( ) < ( ), ( ) = ( ) | 1 if true, 0 if false. | `>`, `<`, `==` (two equals signs!) |
| ( ) and ( ) | True only if **both** are true. | `and` |
| ( ) or ( ) | True if **at least one** is true. | `or` |
| Not ( ) | Flips true and false. | `not` |
| Join ( ) and ( ) | Sticks two pieces of text together: "hello" + "world" = "helloworld". | `"hello" + "world"` |
| Letter ( ) of ( ) | One character, e.g. letter 1 of "world" = "w". | `"world"[0]` |
| Length of ( ) | How many characters. | `len("world")` |
| ( ) contains ( )? | Is one piece of text inside another? | `"world" in "hello world"` |
| ( ) mod ( ) | The remainder after dividing. | `%` |
| Round ( ) | Rounds to the nearest whole number. | `round(1234.6)` |
| ( ) of ( ) | A maths function: abs, floor, ceiling, sqrt, sin, cos, tan, asin, acos, atan, ln, log, e^, 10^. | `math.fabs(-5)` (add `import math`) |
| Convert text ( ) to number | Turns "12345" into a number you can do sums with. | `int("12345")` |
| Convert number ( ) to text | Turns a number into text. Joining then sticks them: 12345 and 5 → "123455". | `str(12345)` |

### Variables

A variable is a named box that holds a value, like a score or a sensor reading.

| Block | What it does | Python |
| --- | --- | --- |
| (my variable) | Gives back the value inside. Rename it to anything, like X or score. | `X` |
| Set X to ( ) | Puts a number or sensor reading in the box. | `X = 5` |
| Change X by ( ) | Adds to the value. | `X += 1` |
| Hide variable / Show variable | Hides or shows the variable on the stage. | – |

### My Blocks

Make your own block when you use the same group of blocks again and again.

- **Define ( )** – build the new block. Give it a name and any inputs (like *speed*).
- **(your block)** – use it anywhere in your program.

```python
import rcu

def drive(speed):        # define a block called "drive" with one input
    rcu.SetMotor(1, speed)
    rcu.SetMotor(2, speed)

drive(100)               # use it
```

**Rules for My Blocks:**

- Don't give an input the same name as the block.
- A block that uses itself inside its own definition can crash the program.
- Every block needs its own name, even if the inputs differ. *Motor forward (speed) (angle)* and *Motor forward (time)* clash. Rename them, e.g. *Motor forward by speed* and *Motor forward by time*.

Original pages: [控制器](https://www.yuque.com/zmrobo/zmrobo3/lgc0pp), [马达](https://www.yuque.com/zmrobo/zmrobo3/fh2803), [传感器](https://www.yuque.com/zmrobo/zmrobo3/elb5c7), [显示](https://www.yuque.com/zmrobo/zmrobo3/wpewgw), [播放](https://www.yuque.com/zmrobo/zmrobo3/qaihyt), [无线](https://www.yuque.com/zmrobo/zmrobo3/ouxges), [控制](https://www.yuque.com/zmrobo/zmrobo3/bq5eax), [运算](https://www.yuque.com/zmrobo/zmrobo3/btg0rg), [变量](https://www.yuque.com/zmrobo/zmrobo3/vy32hv), [自制积木](https://www.yuque.com/zmrobo/zmrobo3/ydhpng)

## Extensions: extra sensors and the AI camera

The editor only shows the basic blocks at first. To get more, click **Add Extension** (bottom left) and pick from the extension library: Sensors, AI, DALL, Pen and others. Once added, the new blocks appear in the block list.

### Extension sensors

| Block | What it does | Values | Python |
| --- | --- | --- | --- |
| Gyro sensor ( ) (calibrate/reset) | Calibrate sets the current position as zero. Reset goes back to factory settings. Calibrating takes a moment. | P1–P8; 1 = calibrate, 2 = reset | `rcu.SetAHRS(1, 1)` |
| Gyro sensor ( ) ( ) value | Reads tilt, acceleration or spin. | roll, pitch, yaw (in 0.1°); aX/aY/aZ (0.01 g); gX/gY/gZ (0.1°/s) | `rcu.GetAHRS(1, 1, 0)` |
| Laser sensor ( ) value mode ( ) | Distance to an object. | 20–2000 mm; mode 0 = standard (up to about 1.2 m), 1 = long range | `rcu.GetLaserDist(1, 0)` |
| Infrared distance sensor ( ) value | Rough distance from infrared strength. | 1–10 (no unit) | – |
| Gesture sensor ( ) value | Which hand wave it saw. | 0 none, 1 left, 2 right, 3 down, 4 up, 5 forward, 6 back, 7 clockwise, 8 anticlockwise | – |
| Air pressure sensor ( ) value | Air pressure. | 300–1100 | – |
| Temperature & humidity sensor ( ) | Temperature or humidity. | 0 = temperature (−40 to 125 °C), 1 = humidity (0–100 %RH) | `rcu.GetSht30(1, 0)` |
| Magnetic sensor ( ) | Magnet strength or which pole is near. | strength 0–2000; direction 0 none, 1 S pole, 2 N pole | `rcu.GetMagnetic(1, 0)` |
| QR scan camera P8 value | ID of the QR code it sees. Always on port P8. | 0–255 (0 = none) | `rcu.GetScanCamera()` |
| Smart Eye ( ) value | Infrared distance. | 0–15 cm | `rcu.GetSmartEyeDist(1)` |
| Smart Eye ( ) IR receive | A number sent by another device's infrared. | – | `rcu.GetSmartEyeIRcode(1)` |
| Smart Eye ( ) IR send ( ) | Sends a number by infrared. | 0–255 | `rcu.SetSmartEyeIRcode(1, 20)` |
| Smart Eye ( ) mode ( ) colour | Sets the light pattern and colour. | – | `rcu.SetSmartEyeMode(1, 1, 0xFF0000)` |
| Smart Eye ( ) colours ○○○○○○○○ | Sets each of its 8 lights separately. | – | `rcu.SetSmartEyeAllLed(1, …)` |
| LED matrix ( ) clear | Turns all the dots off. | – | `rcu.SetDisplayLatticeClear(1)` |
| LED matrix ( ) show pattern brightness ( ) | Draws a 16×16 picture. | pattern code; brightness 0–15 | `rcu.SetDisplayLatticePic(1, "…", 8)` |
| LED matrix ( ) X Y on/off brightness | Turns one dot on or off. | X 1–16, Y 1–16 | `rcu.SetDisplayLatticeXY(1, 10, 5, 1, 8)` |
| LED matrix ( ) show text direction speed brightness | Scrolls text across. | left/right/up/down; speed 0–100; brightness 0–15. No special symbols. | `rcu.SetDisplayLatticeString(1, "HELLO", 0, 100, 8)` |

**LED matrix pattern codes:** each row of 16 dots is written as 4 hex digits. Lighting 1, 2, 3 … 16 dots from the right is `1, 3, 7, f, 1f, 3f, 7f, ff, 1ff, 3ff, 7ff, fff, 1fff, 3fff, 7fff, ffff`.

### AI vision module

The AI camera plugs into the controller's serial port: **P8** on the E6 and E3 controllers, **P5** on the M6. First choose a recognition mode, then read what it sees. The camera picture is 240 × 240, so the centre is (120, 120).

| Block | What it does | Python |
| --- | --- | --- |
| Wait for AI module to switch to ( ) | Switches mode and **waits** until it's ready. | `rcu.SetWaitForAICamData(2, 0)` |
| Set AI vision module ( ) | Switches mode without waiting. | `rcu.SetAICamData(3, 0)` |
| AI vision module data ( ) | Reads raw data slot 1–4 (see the mode table). | `rcu.GetAICamData(1)` |
| Get AI voice command ( ) | Did it hear this voice command? 1 = yes. | `rcu.GetAICamVoice(1077)` |

Each mode has its own block (e.g. *AI ball recognition (X)*) that reads these slots for you:

| No. | Mode | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
| --- | --- | --- | --- | --- | --- |
| 1 | None | – | – | – | – |
| 2 | Colour detection | red count | green count | blue count | yellow count |
| 3 | QR code | value | X | Y | size (0–100) |
| 4 | Ball | X | Y | – | – |
| 5 | Road (line following) | offset 0–240 (240 = line at far left) | – | – | – |
| 6 | Face detection | X | Y | size | – |
| 7 | Image classification | ID: 0 none, 1 food, 2 parcel, 3 recipient | – | – | – |
| 8 | Tag code | ID 0–255 | X | Y | size |
| 9 | Colour learning | sees colour 1? | colour 2? | colour 3? | colour 4? |
| 10 | Face learning | ID 0–10 (0 = unknown) | X | Y | size |
| 11 | Gesture (rock-paper-scissors) | ID: 0 none, 1 paper, 2 rock, 3 scissors | X | Y | size |
| 12 | Image learning | ID 0–4 | – | – | – |
| 13 | Traffic signs | ID: 0 none, 1 forward, 2 back, 3 left, 4 right, 5 stop | X | Y | size |

For the learning modes (9, 10, 12), teach the camera first: while the program runs, point it at the colour, face or object and use the module's scroll wheel to save it.

**Try it – line follower:**

```python
import rcu

rcu.SetWaitForAICamData(5, 0)       # road mode
while True:
    offset = rcu.GetAICamData(1)
    if offset > 130:                 # line is to the left
        rcu.SetMotor(1, 10)
        rcu.SetMotor(2, 30)
    elif offset < 110:               # line is to the right
        rcu.SetMotor(1, 30)
        rcu.SetMotor(2, 10)
    else:                            # line is centred
        rcu.SetMotor(1, 30)
        rcu.SetMotor(2, 30)
```

(The Chinese manual's version of this example has its two `if` tests overlapping. The version above fixes it.)

**Try it – rock, paper, scissors:**

```python
import rcu

rcu.SetWaitForAICamData(11, 0)      # gesture mode
names = ["Show me!", "Paper", "Rock", "Scissors"]
while True:
    rcu.SetLCDClear(0x0000)
    rcu.SetDisplayString(1, names[rcu.GetAICamData(1)], 0xFFE0, 0x0000)
    rcu.SetWaitForTime(1)
```

### AI voice commands (spoken in Mandarin)

The AI module only understands **Mandarin**. Say the wake word first, then a command. Put the number into *Get AI voice command* (or `rcu.GetAICamVoice(number)`).

| Say this | Pinyin (how to say it) | Meaning | Number |
| --- | --- | --- | --- |
| 小鸣同学 | xiǎo míng tóng xué | Wake word (“Hey Xiaoming”) | 514 |
| 再见 | zài jiàn | Goodbye (stop listening) | 771 |
| 前进 | qián jìn | Forward | 1025 |
| 后退 | hòu tuì | Backward | 1027 |
| 左转 | zuǒ zhuǎn | Turn left | 1029 |
| 右转 | yòu zhuǎn | Turn right | 1030 |
| 停止 | tíng zhǐ | Stop | 1031 |
| 开始运行 | kāi shǐ yùn xíng | Start running | 1033 |
| 打开彩灯 / 关闭彩灯 | dǎ kāi cǎi dēng / guān bì cǎi dēng | Light on / light off | 1034 / 1035 |
| 亮红灯, 亮绿灯, 亮蓝灯, 亮黄灯, 亮紫灯, 亮青灯 | liàng hóng / lǜ / lán / huáng / zǐ / qīng dēng | Red, green, blue, yellow, purple, cyan light | 1036–1041 |
| 一号 / 二号 / 三号 / 四号 正转 | yī / èr / sān / sì hào zhèng zhuǎn | Motor 1–4 forwards | 1042–1045 |
| 一号 … 四号 停止 | … hào tíng zhǐ | Motor 1–4 stop | 1046–1049 |
| 一号 … 四号 反转 | … hào fǎn zhuǎn | Motor 1–4 backwards | 1073–1076 |
| 快一点 / 慢一点 | kuài yì diǎn / màn yì diǎn | Faster / slower | 1050 / 1051 |
| 速度 20 / 40 / 60 / 80 / 100 | sù dù èr shí … | Speed 20 … 100 | 1054, 1056, 1058, 1060, 1062 |
| 跳个舞 | tiào ge wǔ | Dance | 1063 |
| 唱个歌 | chàng ge gē | Sing | 1064 |
| 你是谁 | nǐ shì shuí | Who are you? | 1065 |
| 变变变 | biàn biàn biàn | Transform! | 1066 |
| 发射 | fā shè | Launch / fire | 1067 |
| 表演一下 | biǎo yǎn yí xià | Perform | 1068 |
| 指令一 / 二 / 三 / 四 执行 | zhǐ lìng yī … zhí xíng | Run command 1–4 | 1069–1072 |
| 播放音乐 | bō fàng yīn yuè | Play music | 1281 |
| 上一首 / 下一首 | shàng yì shǒu / xià yì shǒu | Previous / next song | 1282 / 1283 |
| 大声点 / 小声点 | dà shēng diǎn / xiǎo shēng diǎn | Louder / quieter | 1284 / 1285 |
| 暂停播放 | zàn tíng bō fàng | Stop music | 1286 |
| 计时 10秒 / 30秒 / 1分钟 / 2分钟 / 5分钟 | jì shí … | Timer 10 s, 30 s, 1, 2, 5 min | 1537–1541 |
| 打开语音 / 关闭语音 | dǎ kāi yǔ yīn / guān bì yǔ yīn | Voice on / off | 1793 / 1794 |

Original pages: [扩展模块](https://www.yuque.com/zmrobo/zmrobo3/extend), [扩展传感器](https://www.yuque.com/zmrobo/zmrobo3/gb5634), [AI模块](https://www.yuque.com/zmrobo/zmrobo3/oiko54)

## Hardware product help

ZMROBO 3.0 works with many ZMROBO kits. To pick yours, click the **robot icon** in the bottom-right corner of the editor.

Kit guides (English Help Center first, Chinese original in brackets where there is one):

- Intelligence Storm – [English](https://www.yuque.com/zmrobo-en/intelligence_storm) ([智能风暴](https://www.yuque.com/zmrobo/jmc2108))
- RoboRun – [English](https://www.yuque.com/zmrobo-en/roborun) ([驰程一号](https://www.yuque.com/zmrobo/roborun))
- Defender WiseKit – [English](https://www.yuque.com/zmrobo-en/wisekit) ([捍卫者-小威奇](https://www.yuque.com/zmrobo/jmc2106))
- Tianshu Programming Set – Chinese only ([天枢编程](https://www.yuque.com/zmrobo/2131a))
- Creative Expansion Set – Chinese only ([创意扩展](https://www.yuque.com/zmrobo/2104))
- Controllers, sensors and motors – [Electronic Hardware Manual](https://www.yuque.com/zmrobo-en/hardware)

Original page: [硬件产品使用帮助](https://www.yuque.com/zmrobo/zmrobo3/va8iuf)

## FAQ and troubleshooting

**Windows 11: the controller connects but won't download.** Windows 11 can switch off a tool called WMIC that the editor needs.

1. Open **Start → Settings → System → Optional features**.
2. Click **View features**, search for **WMIC**, tick it and click **Next**.
3. Click **Install** and wait.
4. Restart the computer.

**The editor looks stretched or things are in the wrong place.** This happens when Windows display scaling is above 100%.

1. Right-click the ZMROBO 3.0 icon → **Properties**.
2. On the **Compatibility** tab, click **Change high DPI settings**.
3. Tick **Override high DPI scaling behaviour** and save.

**Error: “The controller is not in download/debug mode.”**

- Check the USB cable is plugged in.
- Tap **Download Program** on the controller. The first time, wait about 10 seconds while the driver installs.

**Can't connect to the controller.**

- *Old firmware* → update it ([Firmware Upgrade guide](https://www.yuque.com/zmrobo-en/upgrade)).
- *Bad cable* → use the original ZMROBO cable and check it works.
- *No driver* → install the serial driver (below).

**Installing the controller's serial driver**

1. Connect the controller and tap **Download Program**.
2. Right-click **This PC** → **Properties** → **Device Manager**.
3. Under **Other devices**, find the device whose name starts with `joinmax`. Right-click it → **Update driver**.
4. Choose **Browse my computer for drivers** and select the controller's drive.
5. Follow the prompts.

If Windows says it **can't find the driver**, tap **System Settings → Reset Disk** on the controller and try again.

If it still won't install, download a driver by hand. Try the [RCUCDC driver](https://asset-zmrobo.oss-cn-zhangjiakou.aliyuncs.com/temp/resource/rcucdc.zip) first, then the [other driver](https://asset-zmrobo.oss-cn-zhangjiakou.aliyuncs.com/temp/resource/others.zip).

Original page: [常见问题](https://www.yuque.com/zmrobo/zmrobo3/question)

## Chinese words you might see

The controller screen and some menus may be in Chinese. Here is what they mean.

| Chinese | Pinyin | English |
| --- | --- | --- |
| 下载程序 / 程序下载 | xià zǎi chéng xù | Download Program (download mode) |
| 运行 | yùn xíng | Run |
| 系统设置 | xì tǒng shè zhì | System Settings |
| 重置磁盘 | chóng zhì cí pán | Reset Disk |
| 主题 | zhǔ tí | Theme (editor settings) |
| 字体大小 | zì tǐ dà xiǎo | Font size (editor settings) |
| 是否显示数字 | shì fǒu xiǎn shì shù zì | Show numbers? (editor settings) |
| 控制器 | kòng zhì qì | Controller (RCU) |
| 马达 | mǎ dá | Motor |
| 传感器 | chuán gǎn qì | Sensor |
| 角色 | jué sè | Role / sprite |
| 积木 | jī mù | Blocks |
| 开 / 关 | kāi / guān | On / off |

## Sources

Translated and adapted from the official [Zmrobo3软件帮助手册](https://www.yuque.com/zmrobo/zmrobo3) (ZMROBO, Chinese), all 24 pages, read 2 December 2026. The English [ZMROBO 3.0 Software](https://www.yuque.com/zmrobo-en/imwc85) manual covers much of the same ground. Screenshots are in the original pages.
