# MyoWare Muscle Sensor (AT-04-001)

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
