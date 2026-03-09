# MyoWare Muscle Sensor (AT-04-001)

## Demo Video

[![Watch the video](https://img.youtube.com/vi/Hg0Q-aHFhmM/0.jpg)](https://youtu.be/Hg0Q-aHFhmM)

## Reflection

I built a simple program using the MyoWare Muscle Sensor that displays the amount of force I exert with my bicep while flexing. The sensor worked most of the time reliably, and it was very sensitive to even the subtlest changes in muscle activity, making the interaction feel immediate and responsive. However, I found that it was difficult for the sensor to consistently detect intermediate values that don’t jump toward one of the two extremes. This may be adjustable through the gain setting on the sensor, which likely affects how strongly the signal is amplified. The sensor also requires soldering, which can be inconvenient, especially because one of the soldered connections came loose after I got home, and I did not have time to fix it.

One potential idea would be to connect the sensor to p5.js and create visuals that respond immediately to muscle movement, allowing the body to directly interact with an interactive animation or artwork. I have in mind multiple past sketches that I’ve created that would be compatible with this idea. Another interesting direction would be to connect the sensor to a VR system and use different muscle gestures as commands, allowing for more immersive experiences.

## Arduino Code

```
#include <SPI.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128 // OLED display width, in pixels
#define SCREEN_HEIGHT 32 // OLED display height, in pixels

#define OLED_RESET     -1 // Reset pin # (or -1 if sharing Arduino reset pin)
#define SCREEN_ADDRESS 0x3C ///< See datasheet for Address; 0x3D for 128x64, 0x3C for 128x32
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(9600);
   if(!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for(;;); // Don't proceed, loop forever
  }
  display.clearDisplay();
display.drawRect(0, 0, display.width()-1, display.height()-1, SSD1306_WHITE);
display.display();
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  display.clearDisplay();
display.fillRect(0, 0, map(sensorValue, 0, 1024,0,display.width()), display.height(), SSD1306_WHITE);
  display.display();
  delay(50);        
}

```
## Schematics

<p align="center">
  <img src="https://github.com/user-attachments/assets/368653a5-9e0b-4f8c-9e82-29abdedef245" width="500">
</p>

## Description

The MyoWare Muscle Sensor measures muscle activation using electromyography (EMG), which detects the electrical signals sent by the central nervous system to control muscle contraction and relaxation. 


<p align="center">
  <img src="https://github.com/user-attachments/assets/7384930d-4294-4aeb-8a5e-c7a9e03c10ab" width="300">
</p>


It provides two output modes: an analog output signal ranging from 0 to 1024 (less to more contracted), and a raw EMG signal with a typical amplitude of 0–10 mV and a frequency range of 50–150 Hz. The sensor operates on a single power supply between 2.9 V and 5.7 V and includes two ground pads. In addition, it has a shield pad, which connects to the circuit’s shielding layer to reduce electrical noise and improve signal stability. To measure electrical activity in muscles, the sensor uses two electrode snaps connected to electrodes placed at the middle and end of the target muscle group, respectively, along with an additional reference electrode cable attached to a nearby non-adjacent muscle or bony area.


<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/cc19a229-3ee9-42e1-98c0-6630e2675402" />
</p>


## Common Uses

Electromyography is typically used in a medical context to detect muscle disorders or issues in the transmission of electrical signals from motor nerves to muscles, particularly when a patient reports symptoms such as muscle weakness or numbness. The additional analog output of the MyoWare Muscle Sensor, however, allows for easier communication with microcontrollers and integrated circuits. Nowadays, EMG sensors are also widely used in fields including robotics and prosthetics. For instance, the EMG sensor can be attached to the forearm muscle group to control an artificial hand based on the user’s muscle activity in the forearm to open, close, or grip. Users can also control the movement of a robot based on their muscle contraction and relaxation via EMG sensors, allowing human muscle signals to function as an intuitive interface for robotic systems.

## Tutorial and Resources

- Video tutorial to set up the MyoWare Muscle Sensor and connect it with a servo motor:  
  https://www.youtube.com/watch?v=TW4uw5EmYKQ

- Tutorial on linking the MyoWare Muscle Sensor to an Arduino microcontroller:  
  https://theorycircuit.com/arduino-projects/myoware-muscle-sensor-interfacing-arduino/

- More on EMG:  
  https://my.clevelandclinic.org/health/diagnostics/4825-emg-electromyography

- Official website (they released the 2.0 version of the original MyoWare Muscle Sensor):  
  https://myoware.com/products/muscle-sensor/

## Where to Find

- Recommended:  
  https://internal.itp.nyu.edu/er/equipment.php?model=716&inShop

- Amazon:  
  https://www.amazon.com/stores/page/0188F86A-EAD7-4C77-9F1D-E1DA5DD814D1?ingress=2&lp_context_asin=B0CZPQVD7V&lp_context_query=myoware%20muscle%20sensor&visitId=efbb1ed9-df62-4745-8948-61782f84bee6&store_ref=bl_ast_dp_brandLogo_sto&ref_=ast_bln

## Applications in Devices / Projects

### Myoelectric Sensor-Controlled Hand Prosthesis

**Link:**  
https://projecthub.arduino.cc/luiz_coppini/myoelectric-sensor-controlled-hand-prosthesis-0a3281

 <img src="https://github.com/user-attachments/assets/e7da652a-834f-41dc-ae84-da388d2548b5" width="500">

**Description:**  
A project that uses the MyoWare Muscle Sensor to control a 3D-printed robotic arm. The muscle sensor measures muscle contraction and relaxation on the user’s forearm. When the analog value it outputs surpasses a certain threshold, the microcontroller activates five micro-servo motors to simulate open grip / close grip in the robotic arm.

### Virtual Arm Wrestling

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bd100ab7-5e09-4961-9e26-146e929a094a" />

**Link:**  
https://www.hackster.io/pvillacres/virtual-arm-wrestling-66597f

**Description:**  
A game that compares the muscle sensor readings of two players. During the game, the two players are given a set amount of time to flex as hard as they can. A PuttY screen and two LEDs display the competition between the players and indicate who is leading.

### Advanced Gesture Typing Solution

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/929fd331-b3e5-4848-8d63-ffe2373cc1e2" />

**Link:**  
https://www.hackster.io/holgernavarro/advanced-gesture-typing-solution-1481dd

**Description:**  
An assistive device for people with mobility impairments that classifies and identifies six finger gestures using the MyoWare Muscle Sensor. It translates these gestures into distinct keyboard events, allowing typing and even video gaming through simple hand gestures. The classification model is trained on the Edge Impulse platform.
