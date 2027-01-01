<h1 align="center">Robot Control</h1>

<p align="center">
  <b>The service robots of the Amsterdam University of Applied Sciences, run from one dashboard.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/robots-Star%2C%20Pepper%2C%20Maatje%2C%20NAO%2C%20Tessa-351fb7?style=flat-square" alt="Robots: Star, Pepper, Maatje, NAO and Tessa">
  <img src="https://img.shields.io/badge/dashboard-Next.js-351fb7?style=flat-square" alt="Dashboard: Next.js">
  <img src="https://img.shields.io/badge/robot%20app-Android-351fb7?style=flat-square" alt="Robot app: Android">
  <img src="https://img.shields.io/badge/desktop-Mac%20and%20Windows-351fb7?style=flat-square" alt="Desktop: Mac and Windows">
</p>

<p align="center">
  <img src="docs/dashboard.png" alt="The dashboard with three robots side by side. Star is taking a visitor to a classroom, Pepper is ready to start a scenario and Maatje shows its walking controls.">
</p>

This page shows what the software does. The code is in a private repository, so there is nothing to download here.
The interface is in Dutch, and the robots in the screenshots are simulated.

## What you can do with it

- Type a sentence and the robot says it. Visitors can also ask the robot a question, and a language model comes up with
  the answer.
- Add lesson material per course, so students can ask the robot about it in class.
- Drive a robot with a VR headset. On Star and Pepper you see what the robot's camera sees.
- Stop every robot at once with one red button.

Some parts are built but have only been tried with simulated robots so far:

- Driving to a place on the map, with or without a visitor.
- Healthcare students practising a conversation with a robot that plays the patient or the care worker. The conversation
  itself works in the browser.
- Moving the robot's head and arms along with yours in VR.

<p align="center">
  <img src="docs/apps.png" alt="The start screen with seven apps: open day, lesson, role play, activities, faces, map and VR headset.">
</p>

## How it works

There are two parts. An Android app runs on the tablets of Star and Pepper. It listens, asks the language model for an
answer and lets the robot speak. If the dashboard is offline, the app carries on by itself.

The dashboard is a Next.js app on a computer of the team. It checks every robot every five seconds and reconnects when one
drops out. It reaches Star and Pepper directly over the network or through the app on their tablet, whichever works.

The robots can also recognise people who gave permission for that. The photos are processed on the team's own computer and
not in the cloud. That calculation is written in Rust and runs as WebAssembly, which took a photo on my laptop from about
1.8 seconds to 0.3.

## License

The text on this page is under the [MIT license](LICENSE). The screenshots, the name and logo of the university and the Robot Control software itself are not.

## Who made it

I build this in a team for the Amsterdam University of Applied Sciences. More of my work is on [gohugo.nl](https://gohugo.nl).
