This project uses an Arduino ultrasonic sensor to measure the distance between the sensor and an object. Python collects the measurements, saves the data, and creates graphs to show how distance changes over time.

I also built a website using DRAFTER where users can configure logging sessions, generate sample data, and view graphs.

Website: https://sachmarine.github.io/arduino-distance-logger/

VIDEO DEMONSTRATION: https://youtu.be/aah21CZzrYk?si=imTH_HqhFUA1Qemu

## Features:

Collects real distance measurements from an Arduino ultrasonic sensor.

Saves measurements in a JSON file.

Generates graphs using Matplotlib.

Uses NumPy for regression analysis.

Displays the latest uploaded Arduino session on the website.

Allows users to run simulated logging sessions without connecting an Arduino.

## Hardware

The project uses an Arduino and an ultrasonic distance sensor.

## Component

Pin

Echo

4

## Trigger

5

## LED

8

## Buzzer

9


The Arduino communicates with the computer over a serial connection at 9600 baud.



## 1. Arduino Data Collection

The Arduino measures the distance to an object and sends the readings to the computer through its serial connection.

The collect_data.py program collects these measurements for a selected amount of time. When the session finishes, it saves:

latest_data.json – contains the collected measurements and session information.

latest_graph.png – a graph generated from the measurements.

## 2. Website and Simulated Data

The website is built using Python and Drafter.

You do not need an Arduino connected to use the website. The Configure Session feature generates simulated distance measurements using Python's built-in random library.

Users can choose a collection duration and graph style. The website then generates randomized readings, creates a graph, and displays the results just like a logging session.

These readings are simulated, not measurements from a physical sensor. This allows the website to demonstrate the logging process even when no Arduino is available.

The homepage also displays the latest uploaded real Arduino session separately from the simulated sessions.

## Run Script

If you wish to run the program, open up your terminal, and simply input "python collect_data.py". Then, the console will ask for a duration. For whatever duration you choose it will 
give you that many data points. If you use an arduino, the arduino will transmit data for only that duration. If you are not using an arduino, you will get a randomized number for 
each data point, for the total duration.
## Running Locally

Compile the website doing "python -m drafter main.py --compile --output-directory _site_test --production --additional-paths latest_data.json --additional-paths latest_graph.png"

Then, start a local server using Drafter via "python -m http.server 8000 --directory _site_test"

## Updating Arduino Sessions Online

Cool, you've done it, but Github doesn't automatically pull your latest trial. You must manually push that to github (I haven't figured out how to automatically do this).

To push it to github for drafter to actually show you the graph, you must do the following commands:

git add latest_data.json latest_graph.png
git commit -m "Update latest Arduino sensor readings"
git push origin main

## Technologies Used

Arduino

Python

Drafter

NumPy

Matplotlib

Python random library

GitHub Pages

ChatGPT (For drafter-related inquiries, as this was allowed)

## Author

Sachchit Shankar
