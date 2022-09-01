# Project structure

The structure of interaction between the main classes and modules of the application, both among themselves and with the outside world, is described.

![project structure](https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/project_structure.png)

# Algorithm

First, the application receives information about the RSSI threshold (at the moment the user does this), which allows the application to determine at what "distance" in the dBm the BLightESP32 application signal should be searched. After that, the search begins and the connection via Bluetooth Low Energy immediately to all devices (lamps) with the BLightESP32 application. The control is carried out from a single interface by all lamps at once. At the same time, other users can be connected to the lamps, so the light modes between users are averaged.

# Getting Started

Here is a description of how you can install and run the application from the source files

### Prerequisites

* Android Studio (2021.1.1 and higher)

### Installation

1. Cloning the repository
   ```bash
   git clone https://github.com/AndrewLaptev/ble_light_mobile
   ```
2. Opening the project in Android Studio
3. We build the project and upload it to the phone (the application will not work in the emulator)

# Usage

<details>
<summary><h4>Step-by-step instruction</h4></summary>

  ### Setup

  Before connecting the application to lamps with BLightESP32 firmware, you can configure it in the `Settings` section (drop-down menu on the main screen):
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img10.png" alt="App screenshot 10" width="230" height="480">
  </p>

  ### User mode

  To use the app, you will need to give permission for the app to access Bluetooth and your location on the device

  1) Launching the application:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img1.png" alt="App screenshot 1" width="230" height="480">
  </p>

  2) We set the slider `RSSI threshold` to the required value, which is measured in `dBm` and interprets the distance to the lamp. The larger the `RSSI threshold` reading is modulo, the larger the lamp search area will be. Then click the search button:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img2.png" alt="App screenshot 2" width="230" height="480">
  </p>

  3) If the lamps are found, the control panel will be displayed on the screen:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img3.png" alt="App screenshot 3" width="230" height="480">
  </p>

  4) Using the sliders, select the desired values of color temperature and brightness, then press the `Send` button, which sends the selected mode to all connected lamps:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img4.png" alt="App screenshot 4" width="230" height="480">
  </p>

  5) To disconnect from the lamps, just go to the main screen of the application via the mobile phone action button `Back`

  ### Developer mode

  The application also has an advanced usage mode that allows you to see all the nearest Bluetooth devices, as well as their RSSI in real time, services and performance values.

  1) To switch to advanced mode, you need to click the drop-down menu icon on the top right of the main application screen and select `Developer mode`:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img5.png" alt="App screenshot 5" width="230" height="480">
  </p>

  2) After pressing the `Scan` button, a list of all available Bluetooth devices nearby will appear on the screen with their names, MAC addresses and RSSI levels displayed:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img6.png" alt="App screenshot 6" width="230" height="480">
  </p>

  3) Clicking on a device from the list will display a dialog box that contains the name of the device, its address, the type of Bluetooth device, as well as the connection and exit buttons of the dialog box:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img7.png" alt="App screenshot 7" width="230" height="480">
  </p>

  4) After successfully connecting to the device, all its services and characteristics will be displayed on the screen. You can find out the values of the characteristic by clicking on it, the type of characteristic will also be displayed in a pop-up message (`Readable`, `Writeble`, etc.). If the characteristic is `Writeble`, a dialog box will appear to record the value:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img8.png" alt="App screenshot 8" width="230" height="480">
  </p>

  5) In the device search interface, there are also `Filter on/off` and `Multiple connect` buttons next to the `Scan` button. The first of them includes a filter when searching for devices and displays only those devices on which the pre-configured BLightESP32 firmware is installed, the second button starts multiple connection to all found devices with BLightESP32 firmware:
  <p align="center">
      <img src="https://github.com/AndrewLaptev/ble_light_mobile/blob/main/docs/images/img9.png" alt="App screenshot 9" width="230" height="480">
  </p>

  <p align="right">(<a href="#top">back to top</a>)</p>
</details>
