# Android Fundamentals

<img width="1919" height="550" alt="image" src="https://github.com/user-attachments/assets/f88cbbe2-0164-4af4-9e72-d2c4271b473c" />

---


<details>
  <summary>Introduction</summary>




### 1. About Android

Android is a mobile operating system developed mainly for smartphones and tablets. It is based on the Linux kernel and commercially supported by Google. It is also used in smart TVs and wearable devices.

- Most Android devices include Google apps such as Google Play and Chrome.
    
- Companies like Samsung and HTC can customize Android.
    
- Applications can be downloaded from different app stores, such as Google Play Store, Amazon Appstore, and Samsung Galaxy Store.
    

### 2. History of Android

- 2003: Android Inc. was founded by Andy Rubin and his team.
    
- 2005: Google acquired Android Inc.
    
- 2007: An early Android prototype was developed.
    
- 2008: The first commercial Android phone, HTC Dream (T-Mobile G1), was released.
    
- 2010: Google launched the Nexus series.
    
- 2014: Google introduced Android One.
    
- 2016: Google launched Pixel smartphones, replacing Nexus.
    
- 2019: Android 10 was released, ending the dessert-naming tradition.
    

### 3. Android Versions

Early Android versions were named after desserts in alphabetical order.

|Version|Name|Release Year|
|---|---|---|
|1.5|Cupcake|2009|
|1.6|Donut|2009|
|2.0|Eclair|2009|
|2.2|Froyo|2010|
|2.3|Gingerbread|2010|
|3.0|Honeycomb|2011|
|4.0|Ice Cream Sandwich|2011|
|4.1|Jelly Bean|2012|
|4.4|KitKat|2013|
|5.0|Lollipop|2014|
|6.0|Marshmallow|2015|
|7.0|Nougat|2016|
|8.0|Oreo|2017|
|9|Pie|2018|
|10–16|Android 10–16|2019–2025|

Important: Android 10 was the first major version to stop using dessert names.

### 4. Hardware

Android supports different hardware architectures, but most devices use ARM (AArch64).

Android devices may contain:

- Touchscreens.
    
- Cameras.
    
- GPS.
    
- Accelerometers and gyroscopes.
    
- Proximity and pressure sensors.
    
- Magnetometers and thermometers.
    
- Gaming controls.
    

Android also supports x86 and x86-64 architectures through emulators and other implementations.

### 5. Checking Android Version

You can find your device's Android version by going to:

Settings → About Device → Android Version

## Quick Revision – Important Points

1. Android is based on the Linux Kernel.
    
2. Google acquired Android Inc. in 2005.
    
3. The first commercial Android phone was HTC Dream (2008).
    
4. Android applications are available through different app stores.
    
5. Most Android devices use ARM architecture.
    
6. Android dessert names ended with Android 10 (2019).
    
7. Android supports smartphones, tablets, TVs, and wearables.
    


---
---
---
---













## 1. Android Operating System

- Android is based on the Linux operating system.
    
- It allows users to execute Linux commands through a Shell.
    
- The Shell is a text-based interface used to communicate with the system.
    
- Example commands:
    
    - `cd /sdcard/` → Navigate to the SD card directory.
        
    - `ls -l` → List files and directories with details.


        ```shell

        emu64x:/ # cd /sdcard/
        emu64x:/sdcard # ls -l

        total 104
        drwxrws--- 2 u0_a143  media_rw 4096 2022-12-28 11:48 Alarms
        drwxrws--x 5 media_rw media_rw 4096 2022-12-28 11:47 Android
        drwxrws--- 2 u0_a143  media_rw 4096 2022-12-28 11:48 Audiobooks
        drwxrws--- 2 u0_a143  media_rw 4096 2022-12-28 11:48 DCIM
        drwxrws--- 2 u0_a143  media_rw 4096 2022-12-28 11:48 Documents
        drwxrws--- 2 u0_a143  media_rw 4096 2023-04-19 01:18 Download
        drwxrws--- 3 u0_a143  media_rw 4096 2022-12-28 11:48 Movies
        drwxrws--- 3 u0_a143  media_rw 4096 2022-12-28 11:48 Music

        ```
    

## 2. Android Software Stack (Architecture)

Android consists of 6 main components (layers):


<img width="1946" height="1239" alt="image" src="https://github.com/user-attachments/assets/719c2b7f-b128-4bba-ad2e-ace13f4314a6" />



### 1. Linux Kernel

- The foundation of Android.
    
- Manages hardware such as cameras, Wi-Fi, Bluetooth, USB, and audio.
    
- Provides security features:
    
| **Kernel-Level Security Features**                                                   |
| ------------------------------------------------------------------------------------ |
| Prevent users from reading each other's files.                                       |
| Prevent users from exhausting each other's memory.                                   |
| Prevent users from exhausting CPU resources.                                         |
| Prevent users from exhausting devices resources, like telephony, GPS, and Bluetooth. |


        
    

### 2. Hardware Abstraction Layer (HAL)

- Acts as a bridge between Android software and hardware.
    
- Provides a standard interface to communicate with hardware.
    
- Supports cameras, sensors, Bluetooth, and input devices.
    
- Allows different manufacturers to use different hardware while maintaining Android compatibility.
    

### 3. Android Runtime (ART)

- Responsible for running Android applications.
    
- Introduced in Android 5.0 (Lollipop), replacing Dalvik.
    
- Uses Ahead-of-Time (AOT) compilation to improve application performance.
    

ART Features:

- Better memory management.
    
- Improved garbage collection.
    
- Better debugging.
    
- Optimized DEX files.
    

### 4. Native C/C++ Libraries

- Libraries written in C and C++.
    
- Used for high-performance operations and low-level hardware interaction.
    
- Applications can access them through JNI (Java Native Interface).
    
- Developers can also use the Android NDK to access native libraries directly from their native code.
    

### 5. Java API Framework

Provides tools and APIs for developing Android applications.

Important components:

- View System.
    
- Resource Manager.
    
- Notification Manager.
    
- Activity Manager.
    
- Content Providers.
    
- Location Manager.
    
- Package Manager.
    

### 6. System Apps

The top layer of Android architecture.

Includes pre-installed applications such as:

- Contacts.
    
- Messaging.
    
- Camera.
    
- Browser.
    
- Calendar.
    
- Maps.
    
- Settings.

> Pre-installed apps can only be modified on rooted devices. However, developers can use them in their applications using the provided APIs. For example, a developer could create an app that uses the camera to scan a QR code.
    

## 3. Dalvik Virtual Machine (DVM)

- Developed by Google and introduced in Android 2008.
    
- Used to execute Android applications.
    
- Uses a register-based architecture.
    
- Applications are packaged in `.dex` files.
    
- Uses Just-in-Time (JIT) compilation.
    
- Was replaced by ART in Android 5.0.
    

Difference between Dalvik and ART:

|Dalvik (DVM)|ART|
|---|---|
|Uses JIT compilation|Initially used AOT|
|Older runtime|Newer runtime|
|Replaced in Android 5.0|Introduced in Android 5.0|
|Less optimized execution|Improved performance|

Note: Modern ART also uses both JIT and AOT techniques.

## 4. Rooting

Rooting means gaining administrator (root) privileges on an Android device.

Android has two main partitions:

- `/system/` → Contains operating system files.
    
- `/data/` → Contains user data and installed applications.
    

Advantages of Rooting:

- More control over the device.
    
- Greater customization.
    
- Easier debugging.
    
- Helps with security assessments.
    

Disadvantages of Rooting:

- Reduces some built-in security protections.
    
- Makes the device more vulnerable to malware.
    
- Can increase security risks.
    

Rooting can sometimes be achieved by unlocking the bootloader through the OEM Unlocking option.

## 5. Important Android Directories


Android's file structure is very similar to other Linux distributions. The directories listed below are some of the most important to consider while conducting Android app assessments.

| **Directory**                     | **Description**                                                                                                                                |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `/data/data`                      | Contains all the applications that are installed by the user                                                                                   |
| `/data/user/0`                    | Contains data that only the app can access                                                                                                     |
| `/data/app`                       | Contains the APKs of the applications that are installed by the user                                                                           |
| `/system/app`                     | Contains the pre-installed applications of the device                                                                                          |
| `/system/bin`                     | Contains binary files                                                                                                                          |
| `/data/local/tmp`                 | A world-writable directory                                                                                                                     |
| `/data/system`                    | Contains system configuration files                                                                                                            |
| `/etc/apns-conf.xml`              | Contains the default Access Point Name (APN) configurations. APN is used in order for the device to connect with our current carrier’s network |
| `/data/misc/wifi`                 | Contains WiFi configuration files                                                                                                              |
| `/data/misc/user/0/cacerts-added` | User certificate store. It contains certificates added by the user                                                                             |
| `/etc/security/cacerts/`          | System certificate store. Permission to non-root users is not permitted                                                                        |
| `/sdcard`                         | Contains a symbolic link to the directories DCIM, Downloads, Music, Pictures, etc.                                                             |

















  
</details>













<details>
  <summary>Android Apps & OS Security</summary>










  
</details>










































