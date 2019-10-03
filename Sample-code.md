````# 08_manual_robot_continuous.py````

````# Use the arrow keys to direct the robot````


````import sys````

````import tty````

````import termios````

````import explorerhat````

````import time````

````import RPi.GPIO as GPIO````



````## Sets up GPIO pin 18 as a PWM output with freq. of 400 Hz.````



````GPIO.setmode(GPIO.BCM)````


````GPIO.setup(18, GPIO.OUT)````


````buzzer = GPIO.PWM(18, 400)````



````UP = 0````


````DOWN = 1````


````RIGHT = 2````


````LEFT = 3````



````speed = 70````



````print("Use the arrow keys to move the robot")````




````print("Press CTRL-c to quit the program")````



````# These functions allow the program to read your keyboard````



````def readchar():````



    ````fd = sys.stdin.fileno()````



    ````old_settings = termios.tcgetattr(fd)````


    ````try:````


        ````tty.setraw(sys.stdin.fileno())````


        ````ch = sys.stdin.read(1)````



    ````finally:````

        ````termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)````

    ````if ch == '0x03':````

        ````raise KeyboardInterrupt````

    ````return ch````



````def readkey(getchar_fn=None):````

    ````getchar = getchar_fn or readchar````

    ````c1 = getchar()````

    ````if ord(c1) != 0x1b:````

        ````return c1````


    ````c2 = getchar()````

    ````if ord(c2) != 0x5b:````

        ````return c1````

    ````c3 = getchar()````

    ````return ord(c3) - 65  # 0=Up, 1=Down, 2=Right, 3=Left arrows````



````# This will control the movement of your robot and display on your screen````

````try: ````

    ````while True:````

        ````keyp = readkey()````

        ````if keyp == UP:````

            ````explorerhat.motor.forwards()````

            ````explorerhat.light.off()````

            ````explorerhat.light.green.on()````

            ````explorerhat.output.one.on()````

            ````explorerhat.output.two.off()````

            ````print 'forward'````

        ````elif keyp == DOWN:````

            ````explorerhat.motor.backwards()````

            ````explorerhat.light.off()````

            ````explorerhat.light.red.on()````

            ````explorerhat.output.one.off()````

            ````explorerhat.output.two.on()````

            ````print 'backward'````

        ````elif keyp == RIGHT:````

            ````explorerhat.motor.one.forwards(speed)````

            ````explorerhat.motor.two.backwards(speed)````

            ````explorerhat.light.off()````

            ````explorerhat.light.blue.on()````

            ````print 'clockwise'````

        ````elif keyp == LEFT:````

            ````explorerhat.motor.two.forwards(speed)````

            ````explorerhat.motor.one.backwards(speed)````

            ````explorerhat.light.off()````

            ````explorerhat.light.yellow.on()````

            ````print 'anti clockwise'````

        ````elif keyp == 'l':````

            ````explorerhat.output.three.on()````

            ````print 'l'````

        ````elif keyp == 's':````

            ````explorerhat.output.three.off()````

            ````print 'l'````

        ````elif keyp == 'h':````

            ````buzzer.ChangeFrequency(800)  ## High frequency````

            ````buzzer.start(50)````

            ````time.sleep(1)````

            ````buzzer.stop()````

        ````elif keyp == ' ':````

            ````explorerhat.motor.stop()````

            ````explorerhat.light.off()````

            ````explorerhat.output.one.off()````

            ````explorerhat.output.two.off()````

            ````print 'stop'````

        ````elif ord(keyp) == 3:````

            ````break````



````except KeyboardInterrupt:````

    ````GPIO.cleanup()````
