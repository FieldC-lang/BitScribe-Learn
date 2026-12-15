Sightline Learn 1.0.0
=====================

A step-by-step course, in the style of BitScribe Learn's C console edition. You
write Sightline in Python. It starts with one print and grows, one lesson at a
time, into a program that watches a person through a webcam or a Raspberry Pi 5
camera and drives motors from what it reads:

  attention          how much they are on task, from where they look and for how long
  focus              which area, thing or person their gaze rests on (from head turn
                     and eye turn, after a short calibration)
  thinking           whether they look at what they think about, or away: an
                     honest guess, never a mind reading, and it says so
  emotion            from the mouth and the brows, with its limits spelled out
  arousal            from blinks, movement and heart rate
  heart rate         from the colour of the forehead (rPPG), with a trust check
  body               torso lean, hands, and a stop gesture
  motors             servos, DC motors and steppers, on the Pi 5's pins (gpiozero,
                     lgpio) or from a PC through a Raspberry Pi Pico over USB serial
  control            deadbands, slew limits, a PID controller, a camera that follows
  safety             arming, an emergency stop file and gesture, a watchdog on the
                     person and one on the board, jam and current limits, consent

16 units and 69 lessons. Almost every exercise happens in a console: you type
Python, it runs, and you see what it prints. Inside the app, Python is CPython
3.14 compiled to WebAssembly (Pyodide), so it works in a browser and on a phone
with no install. With the .deb, your coding tasks also run with your computer's
own Python, and Try it can use a real webcam, a Pi camera and real motors.

It is a separate app from the BitScribe courses and installs next to them.

The exercises
-------------
2117 exercises in all:
  138 console exercises       fill in Python, run it, check what it prints
  1795 practice drills        26 per lesson on average, on real lines of the
                              lesson's code (fill the gap, pick the line, put lines
                              in order, type the line, find the bug, finish a
                              worked example, Parsons problems, spaced and mixed
                              reviews). Every new line a lesson teaches is
                              practised at least once. The line goes back into
                              the lesson's whole program, which Python checks
  69 coding tasks             write the lesson's code; it runs with the lesson's
                              commands and the output is checked
  69 lesson retypes and       retype the program so far, then it runs
  16 unit retypes
  16 unit plans and           put the steps in order (these 32 have no code)
  16 grand plans
There is also a free Console tab, a My code tab (your sightline.py, to download
with a README), and Try it, which runs a whole Sightline with the simulated
camera and motors and shows the last frame and a chart of attention, heart rate
and arousal.

Files in this folder
--------------------
Sightline-Learn-1.0.0.html          The whole course in one file. Open it in any modern browser.
Sightline-Learn-1.0.0.apk           Android 5 to 14 (signed v1 and v2). Package app.sightline.learn.
sightline-learn_1.0.0_all.deb       Debian, Ubuntu, Mint or Raspberry Pi OS (any processor: it is Python).
sightline.py                        Sightline 1.0, the course's finished program.
sightline-learn-1.0.0-source.tar.gz The course text, the app, the Linux helper, the build scripts and the tests.
TEST-REPORT.txt                     What was tested and what came out.
COPYRIGHT.txt                       Licences of the parts that came from elsewhere.
SHA256SUMS.txt                      Checksums for the files above.

Installing
----------
Android: if the phone saves the download as .bin, rename it to .apk with Bin
  Renamer first. Then open it and allow "install unknown apps" for your file
  manager when Android asks. It has its own name and icon, and doesn't replace
  any BitScribe app.

Browser: open Sightline-Learn-1.0.0.html (rename it from .bin first if needed).
  Progress is saved in that browser. Python starts in a second or two the
  first time a lesson runs code.

Linux or a Raspberry Pi:  sudo apt install ./sightline-learn_1.0.0_all.deb
  Then open "Sightline Learn" from the app menu, or run sightline-learn. It
  starts a small helper that only this computer can reach (127.0.0.1, with a
  key in the address), and opens the app in your browser.

Real hardware (for Try it on Linux, or sightline.py on its own)
--------------------------------------------------------------
  Webcam on a PC:           pip install opencv-python
                            python3 sightline.py --camera webcam --consent
  Raspberry Pi 5 camera:    sudo apt install python3-picamera2 python3-opencv python3-gpiozero python3-lgpio
                            python3 sightline.py --camera pi --consent --hw gpio --arm
  PC + Raspberry Pi Pico:   pip install pyserial
                            python3 sightline.py --write-firmware main.py   (copy main.py to the Pico with Thonny)
                            python3 sightline.py --camera webcam --consent --hw serial --port /dev/ttyACM0 --arm
  Check it all:             python3 sightline.py --self-test

The pins Sightline uses, and how far each servo may turn, are in its MOTORS
table, and lesson "Your own room, your own motors" shows how to set your own
in a room.json file. Test with the motors' power switched off first, keep the
emergency stop in reach, and only point the camera at people who have said yes.

What Sightline reads is an estimate from a cheap camera, not a measurement: the
course says where each reading is weak (lighting, skin tone, distance, movement),
and the heart rate is not for medical use.
