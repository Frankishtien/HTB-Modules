# Android Fundamentals

<img width="1919" height="550" alt="image" src="https://github.com/user-attachments/assets/f88cbbe2-0164-4af4-9e72-d2c4271b473c" />

---


<details>
  <summary>Introduction</summary>


- <details>
    <summary>About Android</summary>



  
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
      
  




  </details>







- <details>
    <summary>Android Operating System</summary>



  
  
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




















  
</details>






---







<details>
  <summary>Android Apps & OS Security</summary>



# Android Security Features

## 1. Introduction

Android applications are mainly developed using **Java** and **Kotlin**.

When an application is built, the Android SDK combines the source code, resources, and other required files into an **APK (Android Package Kit)**.

An APK is an archive that contains everything needed to install and run an Android application.

### Main APK Components

| Component | Description |
|---|---|
| `classes.dex` | Contains compiled application bytecode executed by Android Runtime (ART). |
| `AndroidManifest.xml` | Contains application information, components, and permissions. |
| `res/` | Contains application resources such as layouts, images, and strings. |
| `lib/` | Contains native libraries, usually `.so` files. |

Android uses several security features to protect applications, user data, and the operating system.

The most important ones are:

- Application Sandbox
- Application Signing
- Verified Boot



<img width="1158" height="657" alt="image" src="https://github.com/user-attachments/assets/12dffd87-2365-4760-92bf-dad08ff2c0ec" />




---

## 2. Application Sandbox

### What is an Application Sandbox?

Android is based on the Linux operating system. It uses the Linux security model to isolate applications from each other.

Think of each application as having its own private space. Other applications cannot access that space unless access is explicitly allowed.

This security mechanism is called **Application Sandboxing**.

### How Does It Work?

Android assigns each application a unique Linux User ID (UID).

This UID helps the Linux kernel control which files and resources an application can access.

Each application also runs in its own process, providing memory isolation.

For example:

| Application | UID | Process |
|---|---|---|
| App 1 | `u0_a114` | 1466 |
| App 2 | `u0_a119` | 1732 |

Each application has its own private data directory:

```text
/data/data/com.example.app1/
/data/data/com.example.app2/
```

<img width="1500" height="648" alt="image" src="https://github.com/user-attachments/assets/5e71e4a1-888b-4fea-97e6-e06751779acb" />


By default, App 1 cannot access App 2's private files because they belong to different UIDs and are protected by filesystem permissions.

### Practical Example

We can inspect application directories using:

```ruby
ls -l /data/data/
```

Example output:

```ruby
drwx------ u0_a114 u0_a114 ... com.android.chrome
drwx------ u0_a119 u0_a119 ... com.android.camera2
```

The output shows the directory owner and group.

The permissions `drwx------` mean:

- Owner: Read, write, and execute.
- Group: No permissions.
- Others: No permissions.

This helps prevent unauthorized applications from accessing private application data.

### Why Is This Important for Pentesting?

During Android penetration testing, we may find applications storing sensitive information in their internal storage.

The sandbox normally prevents other applications from reading these files.

However, vulnerabilities in application components, such as improperly exposed Content Providers or insecure IPC implementations, may allow unauthorized access to application data.

**Important:** Escaping the underlying Linux sandbox itself generally requires compromising the kernel or another privileged security boundary.

---

## 3. Additional Android Security Protections

Android provides additional security mechanisms to strengthen application and system isolation.

| Security Mechanism | Description |
|---|---|
| SELinux MAC | Enforces mandatory access control policies between applications and system resources. |
| SELinux Sandbox Extension | Provides additional isolation between applications belonging to different physical users. |
| seccomp-bpf | Restricts the system calls that an application is allowed to use. |
| Individual SELinux Sandboxes | Provides SELinux isolation for non-privileged applications under specific conditions, including `targetSdkVersion >= 28`. |
| Limited Filesystem View | Restricts direct access to certain filesystem locations. |

### A. DAC vs. MAC

Android uses different access control mechanisms.

**Discretionary Access Control (DAC)**

DAC controls access based on file ownership and permissions.

For example:

```bash
-rw------- app_user app_user secret.txt
```

Only the owner can read and modify this file.

**Mandatory Access Control (MAC)**

MAC enforces security policies defined by the system.

Even if traditional file permissions allow an operation, SELinux policies may still prevent it.

### B. seccomp-bpf

Applications interact with the Linux kernel through system calls (syscalls).

Examples include:

- `open()`
- `read()`
- `write()`

The `seccomp-bpf` mechanism restricts which system calls an application can use.

This reduces the attack surface if an application is compromised.

### Important Note: World-Accessible Files

Starting with `targetSdkVersion >= 28`, Android disallows the traditional approach of making application data world-accessible.

This helps prevent malicious applications from accessing sensitive files belonging to other applications.

---

## 4. Application Signing

### What Is Application Signing?

Android requires APK files to be digitally signed before they can be installed on a device or uploaded to the Google Play Store.

Application signing helps verify the integrity of an APK and establish the identity of its signing certificate.

In simple terms, it helps detect unauthorized modifications to an application package.



### APK Signature Schemes

Android introduced different APK signature schemes over time.

| Signature Scheme | Introduced In |
|---|---|
| v1 (JAR Signing) | Supported by older Android versions |
| v2 | Android 7.0 |
| v3 | Android 9 |
| v4 | Android 11 |


<img width="1500" height="1443" alt="image" src="https://github.com/user-attachments/assets/53fe0bdd-b27a-4a2f-8d72-b2063581b8a1" />



### Main Differences

**v1 - JAR Signing**

- Uses the traditional JAR signing mechanism.
- Does not cover every part of the APK, such as certain ZIP metadata.
- Has security limitations that were addressed by newer schemes.

**v2 and v3**

- Provide stronger APK integrity verification.
- Detect unauthorized modifications to the APK.
- Help prevent attacks involving unauthorized DEX injection.

**v4**

- Uses a Merkle hash tree to verify APK integrity.
- Stores its signature information in a separate file.
- Requires a corresponding v2 or v3 signature.

### Why Is This Important for Reverse Engineering?

During Android application analysis, we may need to modify an APK.

For example:

1. Decompile the APK.
2. Modify Smali code.
3. Rebuild the APK.
4. Sign the modified APK.
5. Install it on an Android device.

Modifying the APK invalidates its original signature, so we generally need to sign it again using our own key.

### Tools Used for APK Signing

| Tool | Purpose |
|---|---|
| `keytool` | Generates keys and manages Java keystores. |
| `zipalign` | Optimizes the alignment of files inside an APK. |
| `apksigner` | Signs APK files and verifies their signatures. |

### Practical Example

**Step 1: Create a Keystore**

```bash
keytool -genkey -v \
-keystore key.keystore \
-validity 1000 \
-keyalg RSA \
-alias mykey
```

<img width="1407" height="627" alt="image" src="https://github.com/user-attachments/assets/b3eb4c7b-3448-474b-afae-fd9e4870dae2" />


> the values in orange HTB send it directly to tool by useing thes commands :
> ```ruby
> echo -e "password\npassword\njohn doe\ntest\ntest\ntest\ntest\ntest\nyes" > params.txt
> cat params.txt | keytool -genkey -keystore key.keystore -validity 1000 -keyalg RSA -alias john
> ```


**Step 2: Align the APK**

```bash
zipalign -p -f -v 4 myapp.apk myapp_aligned.apk
```

**Step 3: Sign the APK**

```bash
apksigner sign \
--ks key.keystore \
myapp_aligned.apk
```

**Step 4: Verify the Signature**

```bash
apksigner verify --verbose myapp_aligned.apk
```

---

## 5. Janus Vulnerability (CVE-2017-13156)

### What Is Janus?

Janus is a vulnerability affecting the APK Signature Scheme v1.

It allowed attackers to inject malicious DEX code into certain APK files without invalidating their v1 signatures.

### How Did It Work?

The attack relied on weaknesses in how older Android versions handled APK files and their signatures.

The attacker could:

1. Obtain a legitimate APK signed using v1.
2. Inject a malicious DEX file into the APK.
3. Preserve the validity of the v1 signature in affected scenarios.
4. Install and execute the modified application on a vulnerable device.

The Android Runtime could then load the injected DEX code.

### Affected Versions

According to the module, devices running:

- Android 5.0
- Up to versions earlier than Android 8.1

were affected when using Signature Scheme v1.

### Why Is This Important?

Janus demonstrates why APK integrity verification is important.

Newer signature schemes, such as v2 and v3, provide stronger protection against unauthorized APK modifications.

---

## 6. Verified Boot

### What Is Verified Boot?

Verified Boot is an Android security feature designed to protect the integrity of the operating system.

It ensures that the device boots using authorized and verified system components.

### How Does It Work?

During the boot process, each stage verifies the integrity and authenticity of the next stage.

The process can be summarized as follows:

1. The device starts booting.
2. The bootloader checks the integrity of the next boot stage.
3. Each stage verifies the following stage.
4. If verification succeeds, the device continues booting.
5. If verification fails, the device may refuse to boot or display a warning.


<img width="1500" height="1775" alt="image" src="https://github.com/user-attachments/assets/f9321516-7757-4b7a-9b24-ea132aeb5d93" />




This creates a chain of trust starting from the device's hardware root of trust.

### Rollback Protection

Verified Boot also supports Rollback Protection.

Rollback Protection prevents attackers from installing older, vulnerable versions of the operating system.

For example:

Imagine that Android releases a security update that fixes a vulnerability.

An attacker may try to downgrade the device to an older version that still contains that vulnerability.

Rollback Protection helps prevent this situation.

### Why Is This Important?

Verified Boot protects the operating system itself, while Application Sandboxing protects individual applications.

Both mechanisms help maintain the security of an Android device.

---
---
---
---

## second topic (APK Structure)

---
---
---
---













  
</details>



- <details>
     <summary>APK Structure</summary>


  # APK Structure
  
  ## 1. Introduction
  
  **APK (Android Package Kit)** is the file format used by Android to distribute and install applications.
  
  An APK is essentially a ZIP-based archive that contains all the files and resources required to install and run an Android application.
  
  These files include:
  
  - Compiled application code.
  - Application resources.
  - Images and other assets.
  - Application configuration.
  - Native libraries.
  - Application metadata.
  
  ### How Is Source Code Converted into DEX?
  
  Android applications are commonly developed using Java or Kotlin.
  
  During compilation, the source code is converted into bytecode and then transformed into DEX (Dalvik Executable) format.
  
  The DEX files contain the compiled code that can be executed by Android.
  
  The execution environment depends on the Android version:
  
  - **Dalvik VM:** Used by older Android versions.
  - **Android Runtime (ART):** Used by Android 5.0 and later.
  
  The final APK combines the compiled code with the resources and other required files.
  
  ---
  
  ## 2. Extracting an APK
  
  Since APK files are ZIP-based archives, we can extract their contents using standard Linux tools.
  
  ### Extract the APK
  
  ```bash
  unzip myapp.apk
  ```
  
  ### List the Extracted Files
  
  ```bash
  ls -l
  ```
  
  Example output:
  
  ```ruby
  AndroidManifest.xml
  META-INF/
  assets/
  classes.dex
  kotlin/
  lib/
  res/
  resources.arsc
  ```

  <img width="1500" height="775" alt="image" src="https://github.com/user-attachments/assets/b400ade7-20fd-40d2-89ad-6cff311d9bd8" />



  Each file and directory has a specific purpose.
  
  Understanding these components is important when analyzing Android applications.
  
  ---
  
  ## 3. APK Directory Structure
  
  ### 3.1 META-INF/
  
  The `META-INF/` directory contains signature-related information.
  
  In APKs using the v1 (JAR) signature scheme, this directory typically contains the following files:
  
  ```ruby
  META-INF/
  ├── CERT.RSA
  ├── CERT.SF
  └── MANIFEST.MF
  ```
  
  | File | Description |
  |---|---|
  | `CERT.RSA` | Contains the public key and the signature of `CERT.SF`. |
  | `CERT.SF` | Contains a list of names/hashes of the corresponding lines in the `MANIFEST.MF` file. |
  | `MANIFEST.MF` | Contains a list of names/hashes (usually SHA256 in Base64) for all the files of the APK, and is used to invalidate the APK if any of the files are modified. |
  
  **Why Is This Important?**
  
  Modifying files inside an APK can invalidate its original signature.
  
  After modifying and rebuilding an APK, we generally need to sign it again using our own signing key.
  
  **Note:** This directory structure is associated with v1 signing. Newer signature schemes, such as v2 and v3, use different signature storage mechanisms.
  
  ---
  
  ### 3.2 assets/
  
  The `assets/` directory contains raw files bundled with the application by the developer.
  
  These files can include:
  
  - Images.
  - Videos.
  - PDF documents.
  - Databases.
  - JSON files.
  - Configuration files.
  - Other application data.
  
  Applications can access these files using the Android `AssetManager` API.
  
  Example:
  
  ```ruby
  assets/
  ├── config.json
  ├── database.db
  ├── images/
  └── documents/
  ```
  
  Some frameworks, such as Xamarin, Cordova, and React Native, may also store framework-related files, code, or DLLs in this directory.
  
  **Why Is This Important for Pentesting?**
  
  During APK analysis, the assets directory is worth inspecting because it may contain:
  
  - API endpoints.
  - Application configuration.
  - Hardcoded credentials.
  - Internal URLs.
  - Other sensitive information accidentally included by developers.
  
  Finding sensitive information does not automatically indicate a vulnerability. It must be analyzed and tested.
  
  ---
  
  ### 3.3 lib/
  
  The `lib/` directory contains native libraries used by the application.
  
  These libraries usually have the `.so` extension and contain compiled native code.
  
  Developers can write native application components using languages such as:
  
  - C
  - C++
  
  This is commonly done using the **Android NDK (Native Development Kit)**.
  
  Example directory structure:
  
  ```ruby
  lib/
  ├── arm64-v8a/
  ├── armeabi-v7a/
  ├── x86/
  └── x86_64/
  ```
  
  Each directory contains native libraries compiled for a specific processor architecture.
  
  | Architecture | Description |
  |---|---|
  | `arm64-v8a` | 64-bit ARM architecture. |
  | `armeabi-v7a` | 32-bit ARM architecture. |
  | `x86` | 32-bit x86 architecture. |
  | `x86_64` | 64-bit x86 architecture. |
  
  **Why Is This Important for Pentesting?**
  
  Not all application logic is written in Java or Kotlin.
  
  Some functionality may be implemented in native code.
  
  Therefore, analyzing only DEX files may not reveal the entire application logic.
  
  Useful tools for native library analysis include:
  
  - Ghidra
  - IDA
  - strings
  - readelf
  
  ---
  
  ### 3.4 res/
  
  The `res/` directory contains predefined application resources.
  
  These resources are processed during compilation and assigned resource identifiers that applications can reference at runtime.
  
  Examples include:
  
  - Images.
  - UI layouts.
  - Colors.
  - Fonts.
  - Strings.
  - XML configurations.
  - Screen orientation settings.
  
  Example directory structure:
  
  ```ruby
  res/
  ├── color/
  ├── drawable/
  ├── layout/
  ├── mipmap/
  ├── raw/
  ├── values/
  └── xml/
  ```
  
  | Directory | Purpose |
  |---|---|
  | `color/` | Color resources and color state lists. |
  | `drawable/` | Images and drawable resources. |
  | `layout/` | XML files defining application interfaces. |
  | `mipmap/` | Application launcher icons. |
  | `raw/` | Raw resource files. |
  | `values/` | Strings, colors, dimensions, and styles. |
  | `xml/` | Additional XML configuration files. |
  
  **Why Is This Important for Pentesting?**
  
  Inspecting application resources can help us understand:
  
  - Application interfaces.
  - Screen layouts.
  - Error messages.
  - Application configuration.
  - Network security settings.
  - Other security-related configurations.
  
  ---
  
  ### 3.5 AndroidManifest.xml
  
  The `AndroidManifest.xml` file contains important metadata about the application.
  
  It describes the application and defines components and settings that Android needs to manage it.
  
  Some important information includes:
  
  | Information | Description |
  |---|---|
  | Package Name | The unique identifier of the application. |
  | SDK Version | Minimum and target Android API information. |
  | Build Version | Application version information. |
  | Permissions | Permissions requested by the application. |
  | NetworkSecurityConfig | Network security configuration. |
  | Activities | Application screens and entry points. |
  | Services | Background application components. |
  | Providers | Components used to manage and share application data. |
  
  **Why Is This Important for Pentesting?**
  
  The Manifest is one of the first files we should inspect during Android security testing.
  
  It helps identify the application's attack surface.
  
  For example, we can investigate:
  
  - Exported Activities.
  - Exported Services.
  - Content Providers.
  - Dangerous permissions.
  - Network security configurations.
  - Application entry points.
  
  These details can reveal potential security weaknesses that require further testing.
  
  ---
  
  ### 3.6 classes.dex
  
  The `classes.dex` file contains the application's compiled Java or Kotlin code in DEX (Dalvik Executable) format.
  
  Android Runtime (ART) executes this bytecode on modern Android devices.
  
  Older Android versions used the Dalvik Virtual Machine (DVM).
  
  #### Multiple DEX Files
  
  Large applications may contain multiple DEX files.
  
  This is supported through a mechanism called **Multidex**.
  
  Example:
  
  ```ruby
  classes.dex
  classes2.dex
  classes3.dex
  classes4.dex
  ```
  
  Each file contains part of the application's compiled code.
  
  **Why Is This Important for Reverse Engineering?**
  
  The DEX files are among the most important targets during Android application analysis.
  
  By analyzing them, we can investigate:
  
  - Application logic.
  - Authentication mechanisms.
  - API communication.
  - Hardcoded secrets.
  - Security checks.
  - Hidden functionality.
  
  #### Useful Tools
  
  | Tool | Purpose |
  |---|---|
  | JADX | Decompiles DEX files into readable Java-like code. |
  | APKTool | Decodes APK resources and disassembles DEX into Smali. |
  | Baksmali | Disassembles DEX bytecode into Smali code. |
  
  **Important:** Decompiled Java-like code is not necessarily identical to the original source code written by the developer.
  
  ---
  
  ### 3.7 resources.arsc
  
  The `resources.arsc` file contains compiled application resource information.
  
  It maps resource identifiers used in the application code to their actual resource values.
  
  For example:
  
  ```ruby
  R.string.app_name → "My Application"
  R.color.primary   → #2196F3
  ```
  
  The file also contains information about different resource configurations and their values.
  
  **Why Is This Important?**
  
  During reverse engineering, we may need to understand how resource identifiers map to actual values.
  
  Tools such as APKTool can decode these resources and make them easier to inspect.
  
  ---
  
  ### 3.8 kotlin/
  
  Some APKs contain a directory named `kotlin/`.
  
  This directory is associated with Kotlin-specific metadata used by Kotlin tooling and related runtime components.
  
  Its presence may provide additional information about Kotlin usage within the application.
  
  ---
  
  ## 4. assets/ vs res/
  
  These two directories may look similar because both contain application resources, but they serve different purposes.
  
  | Feature | assets/ | res/ |
  |---|---|---|
  | Content | Raw application files. | Predefined Android resources. |
  | Access | Android AssetManager. | Android resource APIs. |
  | Resource IDs | Not automatically assigned like `res/` resources. | Assigned resource identifiers. |
  | Processing | Preserves the raw file structure. | Processed during application compilation. |
  
  **Remember:**
  
  - `assets/` is mainly used for raw files bundled by the developer.
  - `res/` is used for structured Android resources that can be referenced through resource IDs.
  
  
  
  



  </details>



---









<details>
  <summary>Android Apps & Development</summary>



- <details>
    <summary>Android Studio</summary>

  
  
  # Android Studio
  
  ## 1. What is Android Studio?
  
  **Android Studio** is the official Integrated Development Environment (IDE) for Android application development. It is based on JetBrains' IntelliJ IDEA.
  
  An IDE is a software environment that provides developers with the tools they need to build applications in one place.
  
  Android Studio provides several features, including:
  
  - Writing and editing code.
  - Managing project files.
  - Building Android applications.
  - Debugging applications.
  - Running apps on Android devices and emulators.
  
  It is available for Windows, Linux, and macOS.
  
  ### Installing Android Studio on Linux
  
  On Debian-based Linux distributions, Android Studio can be installed using the following commands:
  
  **1. Download Android Studio**
  
  ```bash
  wget https://redirector.gvt1.com/edgedl/android/studio/ide-zips/2024.3.1.14/android-studio-2024.3.1.14-linux.tar.gz
  ```
  
  **2. Extract the archive**
  
  ```bash
  tar xvzf android-studio-2024.3.1.14-linux.tar.gz
  ```
  
  **3. Launch Android Studio**
  
  ```bash
  sh android-studio/bin/studio.sh
  ```
  
  After launching Android Studio, the Setup Wizard will appear. Follow the instructions to download the required SDK components and accept the license agreements.
  
  > Note: The version above is used as an example. You should use the latest available version when installing Android Studio.
  
  ### Creating a New Project
  
  To create a new Android project:
  
  1. Open Android Studio.
  2. Click **New Project**.
  3. Select **Empty Views Activity**.
 
  <img width="2984" height="1360" alt="image" src="https://github.com/user-attachments/assets/6dc2e022-d938-40ae-92de-52b1fd91c41c" />


  4. Choose **Groovy DSL (build.gradle)** as the build configuration language.
  5. Enter the application name and package name.
  6. Select Java as the programming language.
  7. Choose the minimum SDK version.
  8. Click **Finish** and wait for the project indexing process to complete.

  <img width="2976" height="1352" alt="image" src="https://github.com/user-attachments/assets/f873473d-e26d-4a56-b6b2-ffec590a252d" />


  ---
  
  ## 2. Android Studio Project Structure
  
  Understanding the Android Studio project structure is important for Android development and reverse engineering.


  <img width="1776" height="1097" alt="image" src="https://github.com/user-attachments/assets/c31d9ea7-e71d-410c-9ed8-70567833a120" />



  A typical Android Studio project contains two main sections:
  
  - `app`
  - `Gradle Scripts`
  
  ### 2.1. App Directory
  
  The `app` directory contains the main files and resources of the application.
  
  | Directory | Description |
  |---|---|
  | `manifest` | Contains the AndroidManifest.xml file, which defines application components, permissions, package information, and other important settings. |
  | `java` | Contains the application's Java source code. |
  | `res` | Contains application resources such as images, layouts, strings, colors, and XML files. |
  
  #### AndroidManifest.xml
  
  The manifest file contains important information about the application, including:
  
  - Package name.
  - Activities, Services, and other application components.
  - Required permissions.
  - Network security configuration.
  - Other application settings.
  
  **Pentesting Importance:**
  
  The manifest is one of the first files to examine during Android security testing.
  
  It can help identify:
  
  - Exported components.
  - Unnecessary permissions.
  - Insecure application configurations.
  - Potential attack surfaces.
  
  #### Java Directory
  
  This directory contains the application's Java source code.
  
  It includes the application logic, such as:
  
  - User authentication.
  - Network communication.
  - Data processing.
  - Application functionality.
  
  **Pentesting Importance:**
  
  Analyzing the source code can help identify hardcoded secrets, insecure logic, weak authentication mechanisms, and insecure data handling.
  
  #### Resources Directory (`res`)
  
  The `res` directory contains non-code resources used by the application.
  
  Common subdirectories include:
  
  | Directory | Description |
  |---|---|
  | `drawable` | Images and graphical resources. |
  | `layout` | XML files that define application user interfaces. |
  | `values` | Strings, colors, dimensions, and other values. |
  | `xml` | Additional XML configuration files. |
  | `mipmap` | Application launcher icons. |
  
  **Pentesting Importance:**
  
  Resources may reveal useful information, such as API endpoints, server addresses, application settings, and network security configurations.
  
  ### 2.2. Gradle Scripts
  
  Gradle is the build system used by Android Studio to compile and package applications.
  
  Two important files are:
  
  #### build.gradle
  
  This file defines the build configuration for the project or application module.
  
  It can contain:
  
  - Project dependencies.
  - Build types.
  - Build configurations.
  - Code optimization settings.
  
  Example:
  
  ```gradle
  dependencies {
      implementation 'androidx.appcompat:appcompat:1.7.0'
  }
  ```
  
  This example adds the AndroidX AppCompat library as a project dependency.
  
  Gradle can also be configured to generate different APK versions from the same project, with different features or configurations.
  
  #### proguard-rules.pro
  
  This file contains custom rules for ProGuard.
  
  ProGuard can perform several operations:
  
  | Operation | Description |
  |---|---|
  | Code Shrinking | Removes unused code. |
  | Optimization | Optimizes application code. |
  | Obfuscation | Makes code harder to understand by changing class and method names. |
  
  For example, a class named `UserAuthentication` might be renamed to `a` after obfuscation.
  
  Obfuscation makes reverse engineering more difficult, but it does not prevent it.
  
  ---
  
  ## 3. Types of Android Applications
  
  Mobile applications can be divided into three main types based on the technologies used to develop them.
  
  ### 3.1. Native Applications
  
  Native applications are developed specifically for a particular operating system.
  
  Android native applications are commonly developed using:
  
  - Java
  - Kotlin
  
  They can directly use Android APIs and platform features.
  
  **Pentesting Focus:**
  
  - Android application components.
  - Permissions.
  - Local data storage.
  - Inter-Process Communication (IPC).
  - Application security configurations.
  
  ### 3.2. Web Applications
  
  Web applications are designed to run inside web browsers on mobile devices.
  
  They are commonly developed using:
  
  - HTML
  - CSS
  - JavaScript
  
  They rely on browser technologies and browser security mechanisms.
  
  **Pentesting Focus:**
  
  - Cross-Site Scripting (XSS).
  - Authentication vulnerabilities.
  - Session management.
  - Insecure client-side logic.
  - Web-based security issues.
  
  ### 3.3. Hybrid Applications
  
  Hybrid applications combine native application features with web technologies.
  
  They commonly use a component called **WebView** to display web content inside a native Android application.
  
  This allows developers to build applications that combine native functionality with HTML, CSS, and JavaScript.
  
  #### What is WebView?
  
  WebView is an Android component that allows an application to display web pages inside its interface without opening an external browser.
  
  Example:
  
  ```java
  WebView webView = findViewById(R.id.webview);
  
  webView.loadUrl("https://example.com");
  ```
  
  This code loads a web page inside the application's WebView.
  
  #### WebView Security
  
  WebView introduces additional security considerations because it combines web content with native application functionality.
  
  Some potential security issues include:
  
  - **Cross-Site Scripting (XSS):** May occur when untrusted content is displayed without proper validation or handling.
  - **Weak SSL/TLS Configuration:** Can expose communication to security risks.
  - **JavaScript Interface Exposure:** An insecure JavaScript interface may allow web content to interact with native application code.
  
  For example:
  
  ```java
  webView.getSettings().setJavaScriptEnabled(true);
  ```
  
  This enables JavaScript execution inside the WebView.
  
  **Important:** Enabling JavaScript is not automatically a vulnerability. The actual risk depends on the content being loaded, the WebView configuration, and the interfaces exposed to JavaScript.
  
  ---
  
  ## 4. Comparison of Application Types
  
  | Application Type | Technologies | Main Security Testing Areas |
  |---|---|---|
  | Native | Java / Kotlin | Permissions, Android components, local storage, IPC |
  | Web | HTML / CSS / JavaScript | XSS, authentication, sessions, web vulnerabilities |
  | Hybrid | Native + Web technologies | WebView security, XSS, JavaScript interfaces, SSL/TLS |
  
  ---
  











  </details>







- <details>
    <summary>Native Apps</summary>



  
  
  # Native Android Applications
  
  ## 1. Introduction to Native Apps
  
  Native Android applications are developed specifically for the Android operating system.
  
  They are commonly built using:
  
  - **Java**
  - **Kotlin**
  
  Developers use Android Studio and the Android SDK to create, build, test, and debug these applications.
  
  From a mobile penetration testing perspective, understanding how native applications work helps us analyze their structure, follow application logic, and identify security vulnerabilities.
  
  ---
  
  ## 2. Understanding Android Layouts (XML)
  
  Android applications use XML files to define their user interfaces.
  
  For example, a screen may contain:
  
  - A text label.
  - A button.
  - An input field.
  
  These elements are defined inside XML layout files, usually located in:
  
  ```text
  app/
  └── src/
      └── main/
          └── res/
              └── layout/
                  └── activity_main.xml
  ```
  
  ### Common UI Elements
  
  | Element | Description |
  |---|---|
  | `TextView` | Displays text on the screen. |
  | `Button` | Creates a clickable button. |
  | `EditText` | Allows users to enter text. |
  | `ConstraintLayout` | Arranges UI elements using constraints. |
  
  ### Example: TextView
  
  ```xml
  <TextView
      android:id="@+id/title"
      android:layout_width="wrap_content"
      android:layout_height="wrap_content"
      android:text="My Application"
      android:textSize="32sp" />
  ```
  
  **Understanding the attributes:**
  
  | Attribute | Description |
  |---|---|
  | `android:id` | Assigns an identifier to the element. |
  | `android:layout_width` | Defines the element's width. |
  | `android:layout_height` | Defines the element's height. |
  | `android:text` | Sets the displayed text. |
  | `android:textSize` | Defines the text size. |
  
  ### Understanding View IDs
  
  Every UI element can have an ID that allows the application code to access it.
  
  For example:
  
  ```xml
  android:id="@+id/button"
  ```
  
  The `@+id` syntax creates a new resource ID.
  
  To reference an existing ID, Android uses:
  
  ```xml
  @id/button
  ```
  
  These IDs can later be accessed from Java or Kotlin using the generated `R` class.
  
  ---
  
  ## 3. String Resources
  
  Instead of writing text directly inside XML layouts, Android allows developers to store application strings in a separate file.
  
  This file is usually located at:
  
  ```text
  res/values/strings.xml
  ```
  
  Example:
  
  ```xml
  <resources>
      <string name="app_name">My Application</string>
      <string name="message">Hello World!</string>
  </resources>
  ```
  
  The string can then be referenced inside a layout:
  
  ```xml
  android:text="@string/message"
  ```
  
  ### Why Use String Resources?
  
  - Makes text easier to manage.
  - Keeps layouts organized.
  - Supports multiple languages through localization.
  - Allows developers to update text from a central location.
  
  **Pentesting Importance:**
  
  During static analysis, application resources may reveal useful information, such as:
  
  - API endpoints.
  - Server addresses.
  - Application messages.
  - Configuration values.
  
  Therefore, resources should be included in the APK analysis process.
  
  ---
  
  ## 4. Understanding MainActivity.java
  
  XML defines how the user interface looks, but application code defines how it behaves.
  
  In a Java-based Android application, the main screen is commonly implemented inside a class such as `MainActivity`.
  
  Example project location:
  
  ```text
  app/
  └── src/
      └── main/
          └── java/
              └── com.example.myapplication/
                  └── MainActivity.java
  ```
  
  Consider the following example:
  
  ```java
  public class MainActivity extends AppCompatActivity {
  
      TextView message;
      Button button;
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
  
          setContentView(R.layout.activity_main);
  
          message = (TextView)findViewById(R.id.message);
          button = (Button)findViewById(R.id.button);
  
          button.setOnClickListener(new View.OnClickListener() {
              @Override
              public void onClick(View v) {
                  message.setText("Hello from Java!");
              }
          });
      }
  }
  ```
  
  Let's understand the important parts.
  
  ### 4.1. MainActivity
  
  ```java
  public class MainActivity extends AppCompatActivity
  ```
  
  This defines a class named `MainActivity`.
  
  It extends `AppCompatActivity`, which provides functionality for building Android activity screens.
  
  An Activity generally represents a single screen of an Android application.
  
  ### 4.2. onCreate()
  
  ```java
  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
  }
  ```
  
  `onCreate()` is an important Activity lifecycle method.
  
  Android calls it when the Activity is being created.
  
  It is commonly used to:
  
  - Initialize UI elements.
  - Load the application layout.
  - Set up event listeners.
  - Prepare initial application data.
  
  ### 4.3. setContentView()
  
  ```java
  setContentView(R.layout.activity_main);
  ```
  
  This method connects the Activity to its XML layout.
  
  In this example, Android loads `activity_main.xml` and uses it to display the screen.
  
  The `R` class is automatically generated during the build process. It provides references to application resources.
  
  For example:
  
  ```java
  R.layout.activity_main
  ```
  
  References the `activity_main.xml` layout resource.
  
  ### 4.4. findViewById()
  
  ```java
  message = (TextView)findViewById(R.id.message);
  
  button = (Button)findViewById(R.id.button);
  ```
  
  `findViewById()` allows Java code to access UI elements using their IDs.
  
  For example:
  
  - `R.id.message` references the TextView.
  - `R.id.button` references the Button.
  
  This creates a connection between the XML layout and the Java code.
  
  ### 4.5. setOnClickListener()
  
  ```java
  button.setOnClickListener(new View.OnClickListener() {
      @Override
      public void onClick(View v) {
          message.setText("Hello from Java!");
      }
  });
  ```
  
  This method defines what happens when the user clicks the button.
  
  - `setOnClickListener()` registers a click listener.
  - `onClick()` runs when the button is clicked.
  - `message.setText()` changes the text displayed by the TextView.
  
  As a result, clicking the button changes the displayed message to:
  
  ```text
  Hello from Java!
  ```
  
  **Important Concept:**
  
  - XML defines the user interface.
  - Java or Kotlin defines the application behavior.
  
  Understanding this separation is useful when analyzing Android application logic.
  
  ---
  
  ## 5. Kotlin Version
  
  Android applications can also be developed using Kotlin.
  
  The following example performs the same operation as the Java example:
  
  ```kotlin
  class MainActivity : AppCompatActivity() {
  
      override fun onCreate(savedInstanceState: Bundle?) {
          super.onCreate(savedInstanceState)
  
          setContentView(R.layout.activity_main)
  
          val message = findViewById<TextView>(R.id.message)
          val button = findViewById<Button>(R.id.button)
  
          button.setOnClickListener {
              message.text = "Hello from Java!"
          }
      }
  }
  ```
  
  ### Java vs Kotlin
  
  | Java | Kotlin |
  |---|---|
  | `extends` | `:` |
  | `void onCreate()` | `fun onCreate()` |
  | `TextView message` | `val message` |
  | `message.setText("Hello")` | `message.text = "Hello"` |
  | Anonymous listener class | Lambda expression |
  
  Both languages can be used to develop Android applications.
  
  During compilation, their code is converted into DEX bytecode, which is executed by the Android Runtime (ART).
  
  **Reverse Engineering Note:**
  
  Tools such as JADX can analyze DEX files and generate Java-like source code. This is useful when examining applications without having access to their original source code.
  
  ---
  
  ## 6. Building and Signing an APK
  
  After developing an application, we need to build it into an APK file so it can be installed on an Android device.
  
  Android Studio provides a wizard for generating signed APKs.
  
  ### Steps to Generate a Signed APK
  
  1. Open the `Build` menu.
  2. Select `Generate Signed Bundle / APK`.
  3. Choose `APK`.
  4. Click `Next`.
  
  ### Understanding APK Signing
  
  Android applications use digital signatures to establish the identity of the application publisher.
  
  The signing process uses a private key associated with a certificate.
  
  Android uses application signatures as part of its application installation and update security mechanisms.
  
  ### Creating a Keystore
  
  To sign the APK, we can create a new keystore by selecting `Create new...`.
  
  A keystore contains signing keys and certificates.
  
  Important fields include:
  
  | Field | Description |
  |---|---|
  | Key Store Path | Location where the keystore is saved. |
  | Password | Protects the keystore. |
  | Key Alias | Identifies the signing key. |
  | Key Password | Protects the selected key. |
  | First and Last Name | Certificate owner information. |
  | Validity | Certificate validity period. |
  
  **Important:** Keep the keystore and private key secure. Losing the signing key can cause problems when publishing updates under the same application identity.
  
  ### Debug vs Release Builds
  
  Android Studio provides different build types.
  
  | Build Type | Description |
  |---|---|
  | `debug` | Used during development and testing. |
  | `release` | Prepared for distribution. |
  
  For this example, select `release` and finish the build process.
  
  After the build completes, Android Studio generates the APK.
  
  A typical output location is:
  
  ```text
  \Android_studio_Projects\HTB-Module\app\build\outputs\apk\release\app-release.apk
  ```
  
  The exact output directory may vary depending on the project configuration and Android Gradle Plugin version.
  

  ---
  
  ## finall app i created 
  
  **`strings.xml`**
  
  ```xml
  <resources>
      <string name="app_name">HTB-Module</string>
      <string name="message">Hello Frankishtien!</string>
      <string name="button">Click Me</string>
  </resources>
  ```
  
  
  ---
  
  **`activity_main.xml`**
  
  
  
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:app="http://schemas.android.com/apk/res-auto"
      xmlns:tools="http://schemas.android.com/tools"
      android:id="@+id/main"
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      tools:context=".MainActivity">
  
      <TextView
          android:id="@+id/message"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"
          android:text="@string/message"
          app:layout_constraintBottom_toBottomOf="parent"
          app:layout_constraintEnd_toEndOf="parent"
          app:layout_constraintStart_toStartOf="parent"
          app:layout_constraintTop_toTopOf="parent" />
  
      <Button
          android:id="@+id/button"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"
          android:text="@string/button"
          app:layout_constraintBottom_toBottomOf="parent"
          app:layout_constraintEnd_toEndOf="parent"
          app:layout_constraintHorizontal_bias="0.524"
          app:layout_constraintStart_toStartOf="parent"
          app:layout_constraintTop_toTopOf="parent"
          app:layout_constraintVertical_bias="0.642" />
  
  </androidx.constraintlayout.widget.ConstraintLayout>
  ```
  
  
  ---
  
  **`MainActivity.java`**
  
  ```java
  package com.example.htb_module;
  
  import android.os.Bundle;
  
  import androidx.activity.EdgeToEdge;
  import androidx.appcompat.app.AppCompatActivity;
  import androidx.core.graphics.Insets;
  import androidx.core.view.ViewCompat;
  import androidx.core.view.WindowInsetsCompat;
  
  
  public class MainActivity extends AppCompatActivity {
  
      TextView message;
      Button button;
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
  
          setContentView(R.layout.activity_main);
  
          message = (TextView)findViewById(R.id.message);
          button = (Button)findViewById(R.id.button);
  
          button.setOnClickListener(new View.OnClickListener() {
              @Override
              public void onClick(View v) {
                  message.setText("Hello from Java!");
              }
          });
      }
  }
  ```
  
  
  ## when i run the app i got an error :
  
  
  <img width="783" height="177" alt="image" src="https://github.com/user-attachments/assets/d3c78895-5a31-4251-99b9-aae5517e7d62" />
  
  
  
  
  > ## We need to import the following Android UI components:
  
  
  
  ```java
  import android.view.View;
  import android.widget.TextView;
  import android.widget.Button;
  ```
  
  ## then run the app and it will work 
  
  
  <img width="427" height="722" alt="image" src="https://github.com/user-attachments/assets/0c767af5-a3fe-4c14-a79b-5ae6f94c372f" />
  
  

  </details>












- <details>
    <summary>Native Code</summary>



  
  
  
  # Native Code in Android
  
  ## 1. What Is Native Code?
  
  Native Code is code written in programming languages such as **C and C++** and compiled into machine code that can run directly on a device's processor.
  
  In Android, developers can use Native Code when they need:
  - Access to low-level system features.
  - Integration with existing C/C++ libraries.
  - Performance optimization for specific tasks.
  - Operations that require native libraries.
  
  However, Native Code is not always faster than Java or Kotlin. Android Runtime (ART) already provides several optimizations for managed code.
  
  ## 2. Android NDK
  
  The **Android Native Development Kit (NDK)** allows developers to include C and C++ code in Android applications.
  
  Native code is usually compiled into shared libraries with the `.so` extension.
  
  For example:
  
  ```text
  libnative-lib.so
  ```
  
  These libraries are included inside the APK and are built for specific processor architectures.
  
  ## 3. Java Native Interface (JNI)
  
  **JNI (Java Native Interface)** is a framework that allows Java or Kotlin code to communicate with native C/C++ code.

  <img width="1500" height="350" alt="image" src="https://github.com/user-attachments/assets/de271b6b-8b1a-479f-8d45-791d84f52b65" />



  It allows an Android application to:
  - Call native functions from Java or Kotlin.
  - Pass data between Java/Kotlin and C/C++.
  - Receive results from native functions.
  
  ### Example: C++ Code
  
  ```cpp
  #include <jni.h>
  #include <string>
  
  extern "C" JNIEXPORT jstring JNICALL
  Java_com_example_myapplication_MainActivity_stringFromJNI(
          JNIEnv* env,
          jobject /* this */) {
  
      std::string hello = "Hello from C++";
      return env->NewStringUTF(hello.c_str());
  }
  ```
  
  **Important parts:**
  
  | Code | Description |
  |---|---|
  | `jni.h` | Provides JNI definitions and functions. |
  | `extern "C"` | Uses C linkage and prevents C++ name mangling. |
  | `JNIEXPORT` | Helps export the native function. |
  | `jstring` | Represents a Java String. |
  | `JNIEnv* env` | Provides access to JNI functions. |
  | `jobject` | Represents the current Java object (`this`) for an instance method. |
  | `NewStringUTF()` | Creates a Java String from the native string. |
  
  The function name follows the traditional JNI naming convention:
  
  ```text
  Java_<package_name>_<class_name>_<method_name>
  ```
  
  For example:
  
  ```text
  Java_com_example_myapplication_MainActivity_stringFromJNI
  ```
  
  This name connects the native function to the Java method.
  
  ## 4. Calling Native Code from Java
  
  The Java class can load the native library and declare a native method.
  
  ```java
  public class MainActivity extends AppCompatActivity {
  
      static {
          System.loadLibrary("myapplication");
      }
  
      public native String stringFromJNI();
  }
  ```
  
  **Explanation:**
  
  - `System.loadLibrary("myapplication")` loads the native library named `libmyapplication.so`.
  - `native` indicates that the method implementation exists in native code rather than Java.
  - `stringFromJNI()` calls the corresponding C++ function.
  
  The application can use the returned value like any other Java String:
  
  ```java
  message.setText(stringFromJNI());
  ```
  
  The native function returns `"Hello from C++"` to the Java code.
  
  ## 5. CMakeLists.txt
  
  Android projects commonly use CMake to configure and build native C/C++ libraries.
  
  Example:
  
  ```cmake
  add_library(
      myapplication
      SHARED
      native-lib.cpp
  )
  ```
  
  **Explanation:**
  
  - `myapplication`: The library name.
  - `SHARED`: Creates a shared library.
  - `native-lib.cpp`: The C++ source file.
  
  The resulting library is typically named:
  
  ```text
  libmyapplication.so
  ```
  
  Notice that `System.loadLibrary()` uses the library name without the `lib` prefix or `.so` extension.
  
  ## 6. Loading Native Libraries
  
  Android provides two common methods for loading native libraries.
  
  ### System.loadLibrary()
  
  ```java
  System.loadLibrary("myapplication");
  ```
  
  Loads a library by its logical name from the supported native library locations.
  
  ### System.load()
  
  ```java
  System.load("/full/path/libupgrade.so");
  ```
  
  Loads a native library using its absolute file path.
  
  Both methods load shared libraries. The difference is how the library is located.
  
  ### Dynamic Loading Example
  
  An application may copy a native library into its private storage and then load it:
  
  ```java
  String path = getFilesDir() + "/libupgrade.so";
  System.load(path);
  ```
  
  In a real implementation, the application must ensure that:
  - The file was copied successfully.
  - The library comes from a trusted source.
  - Its integrity is verified.
  - It matches the device's CPU architecture.
  - The correct native methods are available.
  
  Loading an untrusted library can introduce serious security risks.
  
  ## 7. Native Libraries Inside an APK
  
  Native libraries are usually stored in the `lib/` directory.
  
  Example:
  
  ```text
  lib/
  ├── arm64-v8a/
  │   └── libnative-lib.so
  ├── armeabi-v7a/
  │   └── libnative-lib.so
  ├── x86/
  │   └── libnative-lib.so
  └── x86_64/
      └── libnative-lib.so
  ```
  
  Each directory represents a different CPU architecture:
  
  | Directory | Architecture |
  |---|---|
  | `arm64-v8a` | 64-bit ARM |
  | `armeabi-v7a` | 32-bit ARM |
  | `x86` | 32-bit x86 |
  | `x86_64` | 64-bit x86 |
  
  An application may include multiple versions of the same native library to support different devices.
  
  ## 8. Native Code Analysis in Android Pentesting
  
  Native libraries are important during Android application security assessments because they may contain sensitive functionality that is not directly visible in Java or Kotlin source code.
  
  A security tester should inspect native libraries for:
  
  - Hardcoded secrets, API keys, and credentials.
  - Internal URLs and endpoints.
  - Encryption and authentication logic.
  - Sensitive strings and configuration values.
  - Unsafe memory operations.
  - JNI methods and their interaction with Java code.
  - Insecure loading of external or modified native libraries.
  
  ### Useful Tools
  
  | Tool | Purpose |
  |---|---|
  | JADX | Analyze Java and Kotlin-related code. |
  | APKTool | Decode APK resources and inspect its structure. |
  | Ghidra | Reverse engineer native libraries. |
  | IDA | Disassemble and analyze native code. |
  | strings | Extract readable strings from binary files. |
  | readelf | Inspect ELF file information. |
  
  ### Extracting Native Libraries
  
  First, extract the APK:
  
  ```bash
  unzip application.apk -d extracted/
  ```
  
  Navigate to the native libraries directory:
  
  ```bash
  cd extracted/lib/
  ```
  
  Find all `.so` files:
  
  ```bash
  find . -name "*.so"
  ```
  
  Identify a library's architecture and file type:
  
  ```bash
  file arm64-v8a/libnative-lib.so
  ```
  
  Extract readable strings:
  
  ```bash
  strings arm64-v8a/libnative-lib.so
  ```
  
  These commands are useful starting points before performing deeper analysis with Ghidra or IDA.
  
  ## 9. Security Risks of Dynamic Library Loading
  
  Dynamic loading can become dangerous if an application loads a native library controlled or modified by an attacker.
  
  For example:
  
  1. The application downloads or copies a native library.
  2. The library is stored in an insecure or attacker-modifiable location.
  3. The application loads that library using `System.load()`.
  4. Attacker-controlled native code may execute inside the application's process.
  
  This could lead to code execution with the application's privileges.
  
  **Important:** Using `System.load()` is not automatically a vulnerability. The security issue depends on whether an attacker can modify or replace the library and cause the application to load it.
  
  ### Mitigation
  
  - Load libraries only from trusted sources.
  - Avoid storing executable libraries in attacker-modifiable locations.
  - Verify library integrity before loading.
  - Use a secure update and download mechanism.
  - Validate downloaded files before using them.
  
  








  </details>












- <details>
    <summary>Javascript & WebViews</summary>


  
  
  # JavaScript & WebViews in Android
  
  ## 1. What Is a WebView?
  
  A **WebView** is an Android component that allows developers to display web content directly inside an Android application.
  
  Instead of opening a website in an external browser like Chrome, the application can display the website inside its own interface.
  
  For example:
  - A banking application displaying its help center.
  - A shopping application displaying web-based product pages.
  - An application displaying HTML files stored locally.
  
  A WebView works like a small browser embedded inside an Android application.
  
  ## 2. Why Can WebViews Be Dangerous?
  
  WebViews combine two different environments:
  
  - Android native code (Java/Kotlin).
  - Web technologies (HTML, CSS, and JavaScript).
  
  This connection can introduce security risks when WebView features are configured or used incorrectly.
  
  Common security issues include:
  
  | Vulnerability | Description |
  |---|---|
  | Cross-Site Scripting (XSS) | Untrusted JavaScript may execute inside a WebView page. |
  | Local File Inclusion | Insecure file access may expose local resources. |
  | Insecure JavaScript Interface | Web content may interact with sensitive Android methods. |
  | Insecure File Access | Untrusted content may gain access to local files. |
  
  **Important:** Using a WebView or enabling JavaScript does not automatically create a vulnerability. The actual risk depends on how the application handles content and configures WebView.
  
  ## 3. Creating a WebView
  
  First, create a new Android Studio project.
  
  Open `activity_main.xml` and add a WebView component:
  
  ```xml
  <WebView
      android:id="@+id/webview"
      android:layout_width="match_parent"
      android:layout_height="match_parent" />
  ```
  
  ### Explanation
  
  | Attribute | Description |
  |---|---|
  | `WebView` | Creates a WebView component. |
  | `android:id` | Defines an ID used to access the component from Java or Kotlin. |
  | `layout_width` | Defines the component's width. |
  | `layout_height` | Defines the component's height. |
  | `match_parent` | Makes the component fill the available space of its parent. |
  
  In this example, the WebView takes up the available screen space.
  
  ## 4. Using WebView in Java
  
  Now, open `MainActivity.java` and connect the WebView component to the Java code.
  
  ```java
  package com.example.myapplication;
  
  import androidx.appcompat.app.AppCompatActivity;
  
  import android.os.Bundle;
  import android.webkit.WebView;
  
  public class MainActivity extends AppCompatActivity {
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.activity_main);
  
          WebView webview = (WebView) findViewById(R.id.webview);
  
          webview.getSettings().setJavaScriptEnabled(true);
  
          webview.loadUrl("file:///android_asset/html/index.html");
      }
  }
  ```
  
  ### Understanding the Code
  
  **1. Connecting the WebView**
  
  ```java
  WebView webview = (WebView) findViewById(R.id.webview);
  ```
  
  This line finds the WebView component defined in the XML layout and creates a Java reference to it.
  
  **2. Enabling JavaScript**
  
  ```java
  webview.getSettings().setJavaScriptEnabled(true);
  ```
  
  This enables JavaScript execution inside the WebView.
  
  JavaScript is disabled by default in WebView settings. Developers may enable it when the loaded website requires JavaScript functionality.
  
  However, enabling JavaScript requires careful handling of untrusted content because it can introduce security risks.
  
  **3. Loading an HTML File**
  
  ```java
  webview.loadUrl("file:///android_asset/html/index.html");
  ```
  
  This tells the WebView to load an HTML file stored inside the application's assets directory.
  
  The `file:///android_asset/` prefix is used to access files from the application's `assets` directory.
  
  ## 5. Creating HTML, CSS, and JavaScript Files
  
  WebView can display local HTML pages that use CSS for styling and JavaScript for functionality.
  
  Inside the Android project, create an `assets` directory if it does not already exist.
  
  The project structure should look like this:
  
  ```text
  app/
  └── src/
      └── main/
          ├── java/
          ├── res/
          ├── assets/
          │   ├── html/
          │   │   └── index.html
          │   ├── css/
          │   │   └── style.css
          │   └── js/
          │       └── script.js
          └── AndroidManifest.xml
  ```
  
  ## first make sure you choose Project instead of Android then create folders under `/main/assets/`
  
  <img width="965" height="431" alt="image" src="https://github.com/user-attachments/assets/fe5269e6-e371-49e5-880f-1f3e2f71c131" />
  
  
  
  
  
  Each file has a different purpose:
  
  - **HTML:** Defines the structure and content of the page.
  - **CSS:** Controls the appearance and styling.
  - **JavaScript:** Adds functionality and interaction.
  
  ### 5.1. index.html
  
  ```html
  <html>
  <head>
      <link rel="stylesheet" href="../css/style.css">
      <script src="../js/script.js"></script>
  </head>
  <body>
      <h1>
          <script>printMessage()</script>
      </h1>
  </body>
  </html>
  ```
  
  **Explanation:**
  
  - The `link` element loads the CSS file.
  - The `script` element loads the JavaScript file.
  - The HTML page calls the `printMessage()` function.
  
  ### 5.2. script.js
  
  ```javascript
  function printMessage() {
      document.write("Hello from Javascript");
  }
  ```
  
  This JavaScript file defines a function named `printMessage()`.
  
  When the HTML page calls this function, `document.write()` writes the message into the page.
  
  The WebView then displays the result:
  
  ```text
  Hello from Javascript
  ```
  
  This example demonstrates how HTML and JavaScript work together inside an Android WebView.
  
  ## 6. Loading External Websites
  
  WebView can also display websites hosted on external servers.
  
  For example, to load Google's homepage, replace the local file URL:
  
  ```java
  webview.loadUrl("file:///android_asset/html/index.html");
  ```
  
  
  <img width="1722" height="912" alt="image" src="https://github.com/user-attachments/assets/237cb248-01c9-4a54-8841-943a972b2b0a" />
  
  
  
  With an external URL:
  
  ```java
  webview.loadUrl("https://www.google.com/");
  ```
  
  Now, the WebView displays Google's website inside the Android application.
  
  
  <img width="1682" height="860" alt="image" src="https://github.com/user-attachments/assets/a4b8aab9-1713-4c10-be46-6f8ac34f0943" />
  
  
  
  ### 6.1. Internet Permission
  
  To access external websites, the application needs Internet permission.
  
  Add the following permission to `AndroidManifest.xml`, before the `<application>` element:
  
  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  ```
  
  Example:
  
  ```xml
  <manifest xmlns:android="http://schemas.android.com/apk/res/android">
  
      <uses-permission android:name="android.permission.INTERNET" />
  
      <application
          ... >
  
      </application>
  
  </manifest>
  ```
  
  The `INTERNET` permission allows the application to establish network connections.
  
  It is a normal permission, so Android does not require the user to approve it at runtime.
  
  ## 7. Local Content vs. Remote Content
  
  WebViews can load content from different sources.
  
  | Type | Example | Source |
  |---|---|---|
  | Local Content | `file:///android_asset/html/index.html` | Files stored inside the application. |
  | Remote Content | `https://www.google.com/` | External websites accessed over the Internet. |
  
  ### Local Content
  
  Local content is stored inside the application's assets directory.
  
  Security considerations:
  - Inspect local HTML and JavaScript files.
  - Check whether sensitive information is stored in these files.
  - Review how the application handles access to local resources.
  
  ### Remote Content
  
  Remote content is loaded from an external server.
  
  Security considerations:
  - Use HTTPS.
  - Validate URLs before loading them.
  - Avoid loading untrusted websites into WebViews with sensitive capabilities.
  - Review JavaScript and file access settings.
  
  ## 8. WebView Security Settings
  
  When analyzing an Android application, several WebView methods and settings deserve special attention.
  
  | Method | Security Relevance |
  |---|---|
  | `setJavaScriptEnabled(true)` | Enables JavaScript execution inside the WebView. |
  | `setAllowFileAccess(true)` | Allows access to local files, subject to WebView restrictions. |
  | `setAllowContentAccess(true)` | Allows access to content providers through `content://` URLs. |
  | `addJavascriptInterface()` | Exposes selected Android methods to JavaScript. |
  | `loadUrl()` | Loads local or remote content into the WebView. |
  
  These settings are not automatically vulnerabilities. Their security impact depends on the application's implementation and the content being loaded.
  
  ### 8.1. JavaScript Interfaces
  
  Android allows developers to expose Java objects to JavaScript using:
  
  ```java
  webview.addJavascriptInterface(
      new MyJavaScriptInterface(),
      "Android"
  );
  ```
  
  This creates a JavaScript interface named `Android`.
  
  JavaScript code inside the WebView can use this interface to call methods exposed by the native Android object.
  
  This feature can become dangerous when untrusted web content is loaded into a WebView that exposes sensitive native methods.
  
  An attacker may be able to abuse the exposed functionality, depending on the interface implementation and Android version.
  
  **Pentesting Tip:** Always inspect `addJavascriptInterface()` carefully and identify which methods are exposed to JavaScript.
  
  ### 8.2. Why Does Android Studio Warn About JavaScript?
  
  When developers enable JavaScript:
  
  ```java
  webview.getSettings().setJavaScriptEnabled(true);
  ```
  
  Android Studio may display a security warning related to possible XSS vulnerabilities.
  
  The reason is that JavaScript can execute code inside the loaded page.
  
  If the application displays untrusted content without proper validation or protection, an attacker may be able to inject malicious JavaScript.
  
  Remember:
  
  - JavaScript is not a vulnerability by itself.
  - XSS requires an injection point and unsafe handling of untrusted content.
  - The risk can increase when sensitive JavaScript interfaces or local file access are available.
  
  ### 8.3. Local File Access Risks
  
  WebView supports access to local resources, but insecure configurations may expose sensitive files or content.
  
  Potential problems include:
  
  - Allowing untrusted websites to access local resources.
  - Enabling unnecessary file access.
  - Loading untrusted content alongside local application files.
  - Handling local URLs without proper restrictions.
  
  Local File Inclusion (LFI) in WebView should not be confused with traditional server-side LFI. The actual issue depends on how local resources are accessed and exposed.
  









    
  </details>















- <details>
    <summary>Application Frameworks</summary>







  
  
  # Application Frameworks in Android
  
  ## 1. What Are Application Frameworks?
  
  Building an Android application from scratch can be challenging because it requires different programming languages, tools, and components.
  
  To make development easier, developers use **Application Frameworks**.
  
  An application framework is a collection of libraries, tools, and pre-built components that helps developers build applications faster and maintain them more easily.
  
  Frameworks may provide:
  - User Interface (UI) components.
  - Authentication mechanisms.
  - Error handling.
  - Logging systems.
  - Security-related features.
  
  Different frameworks use different programming languages and technologies. This also means that Android applications may have different internal structures.
  
  ### Why Is This Important for Android Pentesting?
  
  Not every Android application is built using Java or Kotlin.
  
  Some applications use Flutter, Xamarin, React Native, Cordova, or Ionic.
  
  Each framework stores application code differently, so the reverse engineering process and required tools may also differ.
  
  Identifying the framework is an important first step before analyzing an APK.
  
  ---
  
  ## 2. Flutter
  
  **Flutter** is an open-source cross-platform application framework developed by Google.
  
  It allows developers to build applications for multiple platforms using a single codebase.
  
  Supported platforms include:
  - Android
  - iOS
  - Web
  - Desktop
  
  Flutter uses the **Dart** programming language and provides customizable UI components called Widgets.
  
  ### 2.1. Simple Flutter Example
  
  ```dart
  import 'package:flutter/material.dart';
  
  void main() => runApp(MyApp());
  
  class MyApp extends StatelessWidget {
    @override
    Widget build(BuildContext context) {
      return MaterialApp(
        title: 'Hello World App',
        home: Scaffold(
          appBar: AppBar(
            title: Text('My Flutter App'),
          ),
          body: Center(
            child: Text(
              'Hello from Flutter',
              style: TextStyle(fontSize: 28),
            ),
          ),
        ),
      );
    }
  }
  ```
  
  **Important parts:**
  
  | Component | Description |
  |---|---|
  | `main()` | The entry point of the application. |
  | `runApp()` | Starts the Flutter application. |
  | `MyApp` | The main application widget. |
  | `MaterialApp` | Provides the basic application structure. |
  | `Scaffold` | Provides a basic screen layout. |
  | `Text` | Displays text on the screen. |
  
  This application displays `Hello from Flutter` in the center of the screen.
  
  ### 2.2. Flutter Project Structure
  
  A Flutter project may contain the following directories:
  
  ```text
  my_flutter_app/
  ├── android/
  ├── ios/
  ├── lib/
  │   └── main.dart
  ├── web/
  ├── linux/
  ├── macos/
  ├── windows/
  ├── test/
  └── build/
  ```
  
  The most important directory is:
  
  ```text
  lib/
  └── main.dart
  ```
  
  This is where the main Dart application code is usually stored.
  
  Other directories contain platform-specific files and resources.
  
  ### 2.3. Flutter from a Pentesting Perspective
  
  Flutter compiles Dart code into native code.
  
  As a result, Android applications built with Flutter may contain compiled native shared libraries (`.so` files).
  
  For example:
  
  ```text
  lib/
  ├── arm64-v8a/
  │   ├── libflutter.so
  │   └── libapp.so
  └── armeabi-v7a/
      ├── libflutter.so
      └── libapp.so
  ```
  
  The exact files may vary depending on the application and build configuration.
  
  **Why is this important?**
  
  Tools such as JADX are designed to analyze DEX bytecode. They are not suitable for directly decompiling native `.so` libraries into readable source code.
  
  Analyzing these libraries requires specialized reverse engineering tools.
  
  Useful tools include:
  - Ghidra
  - IDA
  
  During static analysis, testers should also inspect the APK resources and native libraries.
  
  ---
  
  ## 3. Xamarin
  
  **Xamarin** is a cross-platform application development framework from Microsoft.
  
  It allows developers to build Android, iOS, and desktop applications using **C#** and Visual Studio.
  
  ### 3.1. Simple Xamarin Example
  
  ```csharp
  using Android.App;
  using Android.OS;
  using Android.Widget;
  
  namespace MyApplication
  {
      public class MainActivity : AppCompatActivity
      {
          Button button;
          TextView message;
  
          protected override void OnCreate(Bundle savedInstanceState)
          {
              base.OnCreate(savedInstanceState);
  
              SetContentView(Resource.Layout.activity_main);
  
              message = FindViewById<TextView>(Resource.Id.message);
              button = FindViewById<Button>(Resource.Id.button);
  
              button.Click += (sender, args) =>
              {
                  message.Text = "Hello World!";
              };
          }
      }
  }
  ```
  
  **How does it work?**
  
  1. The application creates a Button and a TextView.
  2. The user presses the button.
  3. A click event is triggered.
  4. The TextView displays `Hello World!`.
  
  ### 3.2. How Xamarin Compiles Code
  
  Xamarin uses the .NET compilation process.
  
  The C# source code is compiled into:
  
  **CIL (Common Intermediate Language)**
  
  CIL is an intermediate form of code used by the .NET environment.
  
  Depending on the target platform and runtime, this code can be interpreted or compiled into platform-specific machine code.
  
  Unlike native C++ libraries, Xamarin applications commonly contain .NET assemblies with the `.dll` extension.
  
  Some applications may package these assemblies inside a file such as:
  
  ```text
  assemblies.blob
  ```
  
  ### 3.3. Xamarin from a Pentesting Perspective
  
  When analyzing a Xamarin application, testers should look for `.dll` files and other .NET assemblies.
  
  These files can be analyzed using .NET reverse engineering tools.
  
  Useful tools include:
  
  | Tool | Purpose |
  |---|---|
  | ILSpy | Decompiles .NET assemblies into readable code. |
  | dnSpy | Analyzes and debugs .NET applications. |
  | dotPeek | Decompiles .NET assemblies. |
  
  This approach is different from analyzing Java/Kotlin DEX files or native C++ libraries.
  
  ---
  
  ## 4. React Native
  
  **React Native** is a cross-platform framework that allows developers to build mobile applications using JavaScript.
  
  It is based on React and provides components for building mobile user interfaces.
  
  ### 4.1. Simple React Native Example
  
  ```javascript
  import { StatusBar } from 'expo-status-bar';
  import { StyleSheet, Text, View } from 'react-native';
  
  export default function App() {
    return (
      <View style={styles.container}>
        <Text style={styles.text}>Hello From React Native</Text>
        <StatusBar style="auto" />
      </View>
    );
  }
  
  const styles = StyleSheet.create({
    container: {
      flex: 1,
      backgroundColor: '#fff',
      alignItems: 'center',
      justifyContent: 'center',
    },
    text: {
      fontSize: 28,
    },
  });
  ```
  
  **Important components:**
  
  | Component | Description |
  |---|---|
  | `App()` | The main application component. |
  | `View` | A container for other UI components. |
  | `Text` | Displays text. |
  | `StyleSheet` | Defines the component styles. |
  | `StatusBar` | Controls the status bar appearance. |
  
  ### 4.2. React Native from a Pentesting Perspective
  
  In React Native applications, much of the application logic and UI are written in JavaScript.
  
  The framework also creates native Android components, such as `MainActivity`, which help initialize the application.
  
  When the application is prepared for release, its JavaScript code is bundled into a file commonly named:
  
  ```text
  index.android.bundle
  ```
  
  This file contains the bundled JavaScript code and is usually optimized and minified.
  
  During reverse engineering, testers should inspect both:
  
  - Native Android code, to understand application entry points and native functionality.
  - `index.android.bundle`, to analyze the JavaScript application logic.
  
  The JavaScript bundle may reveal:
  - Application logic.
  - API endpoints.
  - Authentication-related functionality.
  - Configuration values.
  - Sensitive information accidentally included in the application.
  
  React Native applications may also have web-related security risks because they use web technologies.
  
  ---
  
  ## 5. Apache Cordova and Ionic
  
  **Apache Cordova** and **Ionic** are frameworks used to build cross-platform applications using web technologies.
  
  They commonly use:
  
  - HTML
  - CSS
  - JavaScript
  
  Unlike Flutter, which renders its UI using its own widget system, Cordova and Ionic use a WebView to display the application interface and execute its web code.
  
  In simple terms, the application contains web content that runs inside an Android application.
  
  ### 5.1. Cordova and Ionic Project Files
  
  During reverse engineering, web assets may be found in different directories.
  
  For example:
  
  **Cordova:**
  
  ```text
  assets/
  └── www/
      ├── index.html
      ├── css/
      └── js/
  ```
  
  **Ionic:**
  
  ```text
  assets/
  └── public/
      ├── index.html
      ├── css/
      └── js/
  ```
  
  The exact structure may vary depending on the framework version and build configuration.
  
  These directories may contain:
  - HTML files.
  - CSS stylesheets.
  - JavaScript files.
  - Application configuration.
  
  ### 5.2. Cordova and Ionic from a Pentesting Perspective
  
  Since these applications use WebView to render their interfaces, testers should inspect the web assets during static analysis.
  
  Important areas include:
  - JavaScript application logic.
  - Hardcoded API endpoints and credentials.
  - WebView configuration.
  - Input handling and possible XSS vulnerabilities.
  - Communication between JavaScript and native Android code.
  
  ---
  
  ## 6. Framework Comparison
  
  The following table summarizes the main differences between the frameworks.
  
  | Framework | Main Language | What to Look For | Useful Tools |
  |---|---|---|---|
  | Native Android | Java / Kotlin | DEX files | JADX, APKTool |
  | Flutter | Dart | Native `.so` libraries | Ghidra, IDA |
  | Xamarin | C# | `.dll` assemblies | ILSpy, dnSpy, dotPeek |
  | React Native | JavaScript | `index.android.bundle` | JavaScript analysis tools |
  | Cordova | HTML, CSS, JavaScript | `assets/www/` | Browser DevTools, code analysis |
  | Ionic | HTML, CSS, JavaScript | `assets/public/` | Browser DevTools, code analysis |
  
  ---
  
  ## 7. Identifying Frameworks During APK Analysis
  
  Before starting reverse engineering, it is useful to inspect the APK structure and look for files associated with different frameworks.
  
  First, extract the APK:
  
  ```bash
  unzip application.apk -d extracted/
  ```
  
  Search for native shared libraries:
  
  ```bash
  find extracted/lib -name "*.so" 2>/dev/null
  ```
  
  Search for JavaScript bundles:
  
  ```bash
  find extracted -name "*.bundle"
  ```
  
  Search for .NET assemblies:
  
  ```bash
  find extracted -name "*.dll"
  ```
  
  Inspect the assets directory:
  
  ```bash
  find extracted/assets -maxdepth 3 -type f
  ```
  
  These commands help identify files that may indicate which framework was used.
  
  **Important:** Finding a single file or directory is not always enough to identify a framework with certainty. Use multiple indicators and inspect the application structure before deciding which analysis approach to follow.
  
  ---
  
  
  







  </details>





















  
</details>






---








<details>
  <summary>Android Application Components and Interprocess Communication</summary>



- <details>
    <summary>Activities</summary>




  
  
  # Android Activities
  
  ## 1. Application Components
  
  Application Components are the main building blocks of an Android application. Each component is responsible for a specific part of the application's functionality.
  
  Android has four main application components:
  
  | Component | Description |
  |---|---|
  | **Activity** | Represents a screen with a user interface. |
  | **Service** | Performs operations in the background. |
  | **Broadcast Receiver** | Receives messages and events from the system or other applications. |
  | **Content Provider** | Manages and shares application data. |
  
  These components are declared in the `AndroidManifest.xml` file.
  
  ### Interprocess Communication (IPC)
  
  IPC is a mechanism that allows different processes to communicate with each other.
  
  Since Android applications usually run in separate processes, IPC allows them to exchange information and interact when necessary.
  
  ---
  
  ## 2. Activities Introduction
  
  An **Activity** is an Android application component that represents a single screen with a user interface.
  
  It allows users to interact with the application and manages the screen's lifecycle.
  
  For example, a banking application may contain several Activities:
  
  - `LoginActivity`: Handles user login.
  - `DashboardActivity`: Displays the main dashboard.
  - `TransferActivity`: Handles money transfers.
  - `SettingsActivity`: Manages application settings.
  
  An Activity can be displayed in different modes, such as:
  
  - Full-screen
  - Floating
  - Embedded
  - Multi-window
  
  Activities can also be started by other Activities, external applications, or system events.
  
  ---
  
  ## 3. Activity Lifecycle
  
  The Activity Lifecycle describes the different states an Activity goes through during its lifetime.
  
  Android uses lifecycle callback methods to notify the application when an Activity changes its state.
  
  
  
  
  
  
  The main lifecycle methods are:
  
  ### 3.1 onCreate()
  
  Called when an Activity is first created.
  
  Developers usually use this method to:
  
  - Initialize the user interface.
  - Load application data.
  - Set up event listeners.
  - Initialize required resources.
  
  Example:
  
  ```java
  @Override
  protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
  
      setContentView(R.layout.activity_main);
  
      Toast.makeText(
          this,
          "Welcome!",
          Toast.LENGTH_SHORT
      ).show();
  }
  ```
  
  The `savedInstanceState` parameter can contain previously saved Activity state.
  
  **Security Note:**
  
  From a penetration testing perspective, `onCreate()` is an important place to examine because developers may initialize sensitive information or process data received through an Intent.
  
  ### 3.2 onStart()
  
  Called when the Activity becomes visible to the user.
  
  At this stage, the Activity is visible but may not yet be ready for user interaction.
  
  ### 3.3 onResume()
  
  Called when the Activity enters the foreground and becomes ready for user interaction.
  
  This is where the user can interact with the screen.
  
  ### 3.4 onPause()
  
  Called when the Activity loses focus.
  
  For example, another Activity or a dialog may appear in front of it.
  
  The Activity may still be partially visible, but it is no longer the active screen.
  
  ### 3.5 onStop()
  
  Called when the Activity is no longer visible to the user.
  
  At this stage, the application can release resources that are no longer needed.
  
  ### 3.6 onDestroy()
  
  Called before an Activity is destroyed.
  
  This may happen when the Activity is closed using `finish()` or when the system destroys it.
  
  However, `onDestroy()` is not guaranteed to run in every situation because Android may terminate the application process directly.
  
  ### 3.7 onRestart()
  
  Called when a stopped Activity is about to start again.
  
  It is followed by `onStart()` and then `onResume()`.
  
  ### Lifecycle Flow
  
  The typical lifecycle sequence is:
  
  
  <img width="1500" height="1811" alt="image" src="https://github.com/user-attachments/assets/174e33ae-5fa7-4e88-ad26-e808a7224456" />
  
  
  
  ---
  
  ## 4. Launching an Activity
  
  An Activity can start another Activity using an object called an **Intent**.
  
  ### 4.1 Understanding Intents
  
  An Intent is a messaging object used to request an action from another application component.
  
  It can be used to:
  
  - Start another Activity.
  - Pass data between Activities.
  - Request actions from other applications.
  
  ### 4.2 Creating an Intent
  
  To start another Activity, create an Intent that specifies the target Activity.
  
  ```java
  Intent intent = new Intent(this, TargetActivity.class);
  ```
  
  You can also attach additional data using `putExtra()`:
  
  ```java
  intent.putExtra("key", "test");
  ```
  
  Here:
  
  - `"key"` is the name of the extra.
  - `"test"` is the value being passed.
  
  ### 4.3 Starting an Activity
  
  Use `startActivity()` to launch another Activity without expecting a result.
  
  ```java
  startActivity(intent);
  ```
  
  If the application needs to receive a result from the launched Activity, the older approach is:
  
  ```java
  int requestCode = 1;
  
  startActivityForResult(intent, requestCode);
  ```
  
  The `requestCode` helps identify which request the returned result belongs to.
  
  > **Note:** `startActivityForResult()` is the older API. Modern Android applications generally use the Activity Result APIs instead.
  
  ### 4.4 Activity Stack Management
  
  Android maintains a back stack for Activities within a task.
  
  When a new Activity starts, it is placed on top of the stack.
  
  For example:
  
  <img width="1500" height="650" alt="image" src="https://github.com/user-attachments/assets/eaecb73a-3abb-435b-82e5-2a452cb55e84" />
  
  
  
  When the user presses the Back button, the current Activity is removed from the stack, and the previous Activity becomes active again.
  
  ### 4.5 Receiving Data Through an Intent
  
  The target Activity can retrieve the data sent by the previous Activity using `getIntent()`.
  
  Example:
  
  ```java
  public class TargetActivity extends AppCompatActivity {
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
  
          setContentView(R.layout.activity_target);
  
          String data = getIntent().getStringExtra("key");
      }
  }
  ```
  
  The method `getStringExtra("key")` retrieves the value associated with the `"key"` extra.
  
  **Security Note:**
  
  When testing Android applications, examine how Activities handle incoming Intent data.
  
  Sensitive values, such as user IDs or session-related information, should not be trusted without proper validation and authorization checks.
  
  ---
  
  ## 5. Returning Results Between Activities
  
  Sometimes an Activity needs to return data to the Activity that started it.
  
  In the older Activity Result approach, the target Activity can return a result using `setResult()` and `finish()`.
  
  Example:
  
  ```java
  Intent resultIntent = new Intent();
  
  resultIntent.putExtra("result_key", "result_value");
  
  setResult(RESULT_OK, resultIntent);
  
  finish();
  ```
  
  Explanation:
  
  - `setResult()` defines the result to return.
  - `RESULT_OK` indicates that the operation completed successfully.
  - `finish()` closes the current Activity.
  
  The original Activity receives the result through `onActivityResult()`:
  
  ```java
  @Override
  protected void onActivityResult(
          int requestCode,
          int resultCode,
          Intent data) {
  
      super.onActivityResult(requestCode, resultCode, data);
  
      if (requestCode == 1) {
  
          if (resultCode == RESULT_OK && data != null) {
  
              String resultData =
                  data.getStringExtra("result_key");
  
          }
      }
  }
  ```
  
  The original Activity can then process the returned data.
  
  
  
  <img width="1500" height="908" alt="image" src="https://github.com/user-attachments/assets/b8aaf2ac-d3b5-4dd6-931c-c59670e80d9c" />
  
  
  
  ---
  
  ## 6. Declaring Activities in AndroidManifest.xml
  
  Every Activity must be declared in the application's `AndroidManifest.xml` file.
  
  The `<activity>` element is used to declare an Activity inside the `<application>` element.
  
  Example:
  
  ```xml
  <application>
  
      <activity android:name=".MainActivity">
  
          <intent-filter>
  
              <action android:name="android.intent.action.MAIN" />
  
              <category android:name="android.intent.category.LAUNCHER" />
  
          </intent-filter>
  
      </activity>
  
  </application>
  ```
  
  ### 6.1 MAIN Action
  
  ```xml
  <action android:name="android.intent.action.MAIN" />
  ```
  
  This identifies the main entry point of the application.
  
  It indicates that this Activity is the primary starting point when the application is launched.
  
  ### 6.2 LAUNCHER Category
  
  ```xml
  <category android:name="android.intent.category.LAUNCHER" />
  ```
  
  This tells Android that the Activity should appear in the device's application launcher.
  
  When the user taps the application icon, Android can launch this Activity.
  
  **Pentesting Importance:**
  
  Identifying the main Activity helps penetration testers understand the application's entry point, navigation flow, and potential attack surface.
  
  ---
  
  ## 7. The Exported Attribute
  
  The `android:exported` attribute controls whether other applications can access and interact with an application component.
  
  It can be used with:
  
  - Activities
  - Services
  - Broadcast Receivers
  - Content Providers
  
  ### 7.1 Exported = true
  
  ```xml
  <activity
      android:name=".MyCustomActivity"
      android:exported="true">
  </activity>
  ```
  
  Setting `android:exported="true"` allows other applications to access and invoke the component, subject to any additional permissions or restrictions.
  
  ### 7.2 Exported = false
  
  ```xml
  <activity
      android:name=".MyCustomActivity"
      android:exported="false">
  </activity>
  ```
  
  Setting `android:exported="false"` prevents other applications from directly accessing the component through normal external component launching.
  
  ### 7.3 Why Is Exported Important in Mobile Pentesting?
  
  An exported Activity may expose functionality that was intended to be used only inside the application.
  
  For example, an application might contain an `AdminActivity` that performs sensitive operations.
  
  If this Activity is exported without proper security checks, another application may be able to launch it.
  
  However, **exported = true does not automatically mean a vulnerability exists.**
  
  The actual security risk depends on:
  
  - What the Activity does.
  - Whether authentication is required.
  - Whether authorization is properly enforced.
  - Whether incoming Intent data is validated.
  - Whether sensitive operations can be triggered by unauthorized applications.
  
  ### 7.4 Testing Exported Activities Using ADB
  
  ADB can be used to launch exported Activities directly.
  
  Example:
  
  ```bash
  adb shell am start -n com.example.myapp/.AdminActivity
  ```
  
  Explanation:
  
  - `adb shell`: Executes a command on the Android device.
  - `am start`: Requests Android to start an Activity.
  - `-n`: Specifies the component name.
  - `com.example.myapp/.AdminActivity`: Identifies the target Activity.
  
  This is useful for testing whether an Activity can be accessed externally.
  
  ---
  
  ## 8. Practical APK Analysis
  
  When analyzing an APK during a mobile penetration test, start by extracting its contents:
  
  ```bash
  apktool d application.apk -o extracted
  ```
  
  Then inspect:
  
  ```text
  extracted/
      AndroidManifest.xml
  ```
  
  Look for Activity declarations:
  
  ```xml
  <activity
      android:name=".MainActivity"
      android:exported="true">
  </activity>
  ```
  
  Pay attention to:
  
  - Activity names.
  - The `android:exported` attribute.
  - Intent filters.
  - Required permissions.
  - Activities that handle sensitive functionality.
  
  You can then use ADB to test accessible Activities and JADX to examine their implementation.
  
  ---
  
  ## 9. Key Takeaways
  
  | Concept | What to Remember |
  |---|---|
  | Application Components | The main building blocks of Android applications. |
  | IPC | Allows different processes to communicate. |
  | Activity | Represents a single application screen. |
  | Activity Lifecycle | Describes the different states of an Activity. |
  | Intent | Requests actions and transfers data between components. |
  | Activity Stack | Maintains the order of Activities within a task. |
  | AndroidManifest.xml | Declares application components and configuration. |
  | MAIN | Identifies the application's main entry point. |
  | LAUNCHER | Makes an Activity available through the application launcher. |
  | Exported | Controls external access to application components. |
  








  </details>











- <details>
    <summary>Services</summary>


  
  
  # Android Services
  
  ## 1. What is a Service?
  
  A **Service** is an Android application component used to perform operations in the background without providing a user interface (UI).
  
  Unlike an Activity, which represents a screen that users interact with, a Service handles tasks that do not require a visible screen.
  
  Common examples include:
  
  - Playing music in the background.
  - Downloading files.
  - Communicating with remote servers.
  - Performing background operations.
  
  For example, a music application can continue playing audio even when the user leaves the application.
  
  Android Services are useful for performing tasks that should not depend on the user keeping a particular screen open.
  
  > **Note:** A Service does not run forever. Android manages application processes and may stop services depending on system resources and background execution restrictions.
  
  ---
  
  ## 2. Types of Android Services
  
  There are three commonly discussed types of Services:
  
  1. Foreground Service
  2. Background Service
  3. Bound Service
  
  ### 2.1 Foreground Service
  
  A **Foreground Service** performs an operation that is noticeable or important to the user.
  
  It must display a persistent notification to inform the user that the service is running.
  
  Examples include:
  
  - Music players.
  - Navigation applications.
  - Audio recording applications.
  
  For example, a navigation application may continue tracking the user's location and providing directions even when the application is minimized.
  
  #### Starting a Foreground Service
  
  On modern Android versions, a foreground service can be started using:
  
  ```java
  startService()
  ```
  
  After starting, the Service must call `startService()` and display a notification within the time limit required by Android.
  
  **Important:** Starting a Foreground Service has additional requirements, including appropriate permissions and service-type declarations on modern Android versions.
  
  ### 2.2 Background Service
  
  A **Background Service** performs operations without requiring direct user interaction or displaying a persistent foreground notification.
  
  Examples include:
  
  - Processing data.
  - Synchronizing application information.
  - Performing background tasks.
  
  #### Background Execution Limits
  
  Starting with Android 8.0 (API level 26), Android introduced background execution limits.
  
  These restrictions prevent applications from continuously running background services when they are not in the foreground.
  
  The main reasons are:
  
  - Reducing battery consumption.
  - Saving system resources.
  - Improving device performance.
  
  For tasks that need to run later or periodically, developers can use tools such as **WorkManager** instead of relying on continuously running background services.
  
  ### 2.3 Bound Service
  
  A **Bound Service** allows other application components to connect to it and interact with its functionality.
  
  It provides a client-server interface that allows components to communicate with the Service.
  
  For example, consider a music application:
  
  - An Activity displays the music player interface.
  - A Service handles music playback.
  - The Activity connects to the Service to control playback and retrieve information.
  
  In this example:
  
  - The Activity acts as the **Client**.
  - The Service acts as the **Server**.
  
  #### Connecting to a Bound Service
  
  A component connects to a Service using:
  
  ```java
  bindService();
  ```
  
  The Service provides an `IBinder` interface that allows the connected component to communicate with it.
  
  Bound Services can also support communication between different processes through Android IPC mechanisms.
  
  ---
  
  ## 3. The Service Class
  
  Android Services are created by extending the `Service` class.
  
  Example:
  
  ```java
  public class ExampleService extends Service {
  
      int startMode;
      IBinder binder;
      boolean allowRebind;
  
      // Service implementation
  }
  ```
  
  Explanation:
  
  | Code | Description |
  |---|---|
  | `extends Service` | Makes the class an Android Service. |
  | `startMode` | Represents the behavior requested if the system kills the Service. |
  | `IBinder binder` | Provides an interface for clients that connect to the Service. |
  | `allowRebind` | Indicates whether clients can reconnect through `onRebind()` after being disconnected. |
  
  This is only a basic structure. A real Service must implement the appropriate lifecycle methods depending on how it is used.
  
  ---
  
  ## 4. Service Lifecycle
  
  Similar to Activities, Services have lifecycle callback methods.
  
  However, their lifecycle depends on how they are started.
  
  There are two main ways to use a Service:
  
  1. Started Service using `startService()`.
  2. Bound Service using `bindService()`.
  
  ### 4.1 Started Service Lifecycle
  
  A Started Service is created when another component requests it using `startService()`.
  
  Its main lifecycle methods are:
  
  | Method | Description |
  |---|---|
  | `onCreate()` | Called when the Service is first created. |
  | `onStartCommand()` | Called whenever the Service receives a start request. |
  | `onDestroy()` | Called when the Service is being destroyed. |
  
  The typical lifecycle flow:
  
  ```text
  startService()
        |
    onCreate()
        |
  onStartCommand()
        |
   Service Running
        |
  stopSelf() / stopService()
        |
    onDestroy()
  ```
  
  A Started Service can continue running even after the component that started it is no longer visible.
  
  It can be stopped in two ways:
  
  **1. The Service stops itself:**
  
  ```java
  stopSelf();
  ```
  
  **2. Another component stops the Service:**
  
  ```java
  stopService(intent);
  ```
  
  ### 4.2 Bound Service Lifecycle
  
  A Bound Service is created when another component connects to it using `bindService()`.
  
  Its main lifecycle methods are:
  
  | Method | Description |
  |---|---|
  | `onCreate()` | Called when the Service is first created. |
  | `onBind()` | Returns the `IBinder` interface used by clients. |
  | `onUnbind()` | Called when all connected clients have disconnected. |
  | `onDestroy()` | Called when the Service is being destroyed. |
  
  The typical lifecycle flow:
  
  ```text
  bindService()
        |
    onCreate()
        |
     onBind()
        |
    Clients Connected
        |
    unbindService()
        |
     onUnbind()
        |
    onDestroy()
  ```
  
  <img width="1500" height="1271" alt="image" src="https://github.com/user-attachments/assets/a33b6428-6deb-40a2-9357-78eed7afe1b8" />
  
  
  
  A Bound Service usually remains active while at least one client is connected.
  
  When all clients disconnect, Android can destroy the Service if it is not also running as a Started Service.
  
  ### Started Service vs. Bound Service
  
  | Started Service | Bound Service |
  |---|---|
  | Started using `startService()`. | Connected using `bindService()`. |
  | Uses `onStartCommand()`. | Uses `onBind()`. |
  | Can continue running after the starting component leaves. | Its bound lifetime depends on connected clients. |
  | Stopped using `stopSelf()` or `stopService()`. | Usually destroyed after all clients disconnect, unless also started. |
  
  **Important:** A Service can be both Started and Bound at the same time. In that case, it follows both lifecycle mechanisms.
  
  ---
  
  ## 5. Declaring Services in AndroidManifest.xml
  
  Services must be declared in the application's `AndroidManifest.xml` file.
  
  Example:
  
  ```xml
  <manifest ...>
  
      <application ...>
  
          <service
              android:name=".MyForegroundService" />
  
          <service
              android:name=".MyBackgroundService" />
  
      </application>
  
  </manifest>
  ```
  
  The `<service>` element tells Android that the application contains a Service.
  
  However, declaring a Service in the Manifest does not automatically start it. The application must explicitly start it or bind to it.
  
  Additional attributes can be used to configure a Service, such as:
  
  - `android:exported`
  - `android:permission`
  - `android:foregroundServiceType`
  






  </details>


- <details>
    <summary>Broadcast Receivers</summary>

  
  
  # Broadcast Receivers
  
  ---
  
  ## 1. What is a Broadcast Receiver?
  
  A **Broadcast Receiver** is an Android application component that listens for and responds to broadcast messages called **Broadcast Intents**.
  
  These broadcasts can be sent by:
  
  - The Android system.
  - Other applications.
  - The same application.
  
  For example, Android can send broadcasts when the device is connected to or disconnected from a power source.
  
  Broadcast Receivers allow applications to respond to events without constantly checking whether something has changed.
  
  ## 2. How Broadcast Receivers Work
  
  A Broadcast Receiver is both:
  
  - **An Android Application Component:** It is one of the four main Android components.
  - **An IPC Mechanism:** It allows different applications or system components to communicate through broadcast messages.
  
  When a matching broadcast is received, Android calls the receiver's `onReceive()` method.
  
  ## 3. Creating a Broadcast Receiver
  
  To create a Broadcast Receiver, we create a class that extends `BroadcastReceiver` and override the `onReceive()` method.
  
  Example:
  
  ```java
  public class MyBroadcastReceiver extends BroadcastReceiver {
  
      @Override
      public void onReceive(Context context, Intent intent) {
  
          String action = intent.getAction();
  
          switch (action) {
  
              case Intent.ACTION_POWER_CONNECTED:
                  // Device connected to power
                  break;
  
              case Intent.ACTION_POWER_DISCONNECTED:
                  // Device disconnected from power
                  break;
          }
      }
  }
  ```
  
  ### Understanding the Code
  
  - `BroadcastReceiver`: The Android class that we extend to create a receiver.
  - `onReceive()`: The method called when the receiver receives a matching broadcast.
  - `Context`: Provides access to application and system information.
  - `Intent`: Contains information about the broadcast event.
  - `getAction()`: Returns the action string that identifies the event.
  
  **Important:** The `onReceive()` method normally runs on the main thread. It should perform only short tasks. Long-running operations should be handled using an appropriate background-work mechanism, such as WorkManager.
  
  ## 4. Registering a Broadcast Receiver
  
  A receiver can be registered in the Android Manifest using the `receiver` element.
  
  Example:
  
  ```xml
  <receiver android:name=".MyBroadcastReceiver">
  
      <intent-filter>
          <action android:name="android.intent.action.ACTION_POWER_CONNECTED" />
          <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED" />
      </intent-filter>
  
  </receiver>
  ```
  
  ### Understanding the Manifest
  
  - `<receiver>`: Declares the Broadcast Receiver component.
  - `android:name`: Specifies the receiver class.
  - `<intent-filter>`: Defines which broadcast actions the receiver should listen for.
  - `<action>`: Specifies an event that the receiver can handle.
  
  **Note:** Declaring a receiver in the Manifest does not mean every broadcast can be received this way. Android applies restrictions to certain broadcasts.
  
  ## 5. Sending Broadcast Intents
  
  Applications can send broadcasts using different methods.
  
  ### sendBroadcast()
  
  ```java
  Intent intent = new Intent("com.example.MY_EVENT");
  sendBroadcast(intent);
  ```
  
  Sends a broadcast to matching receivers without guaranteeing a specific delivery order.
  
  ### sendOrderedBroadcast()
  
  ```java
  Intent intent = new Intent("com.example.MY_EVENT");
  sendOrderedBroadcast(intent, null);
  ```
  
  Sends a broadcast to matching receivers in a defined sequence, generally based on receiver priority.
  
  Depending on the broadcast and receiver configuration, receivers may be able to modify the result or abort further delivery.
  
  ### LocalBroadcastManager
  
  `LocalBroadcastManager` was used to send broadcasts only within the same application process.
  
  However, it has been deprecated since **AndroidX 1.1.0**.
  
  Modern alternatives include:
  
  - LiveData
  - Kotlin Flow
  - SharedFlow
  - Direct callbacks
  
  ## 6. Android 8.0 Broadcast Restrictions
  
  Starting with **Android 8.0 (API level 26)**, Android introduced restrictions on most implicit broadcasts registered through the Manifest.
  
  This means applications targeting API level 26 or higher generally cannot register for most implicit broadcasts in their Manifest.
  
  There are exceptions for certain broadcasts, so not all system broadcasts are restricted.
  
  For more information, see the official Android documentation:
  
  [Broadcast Exceptions – Android Developers](https://developer.android.com/guide/components/broadcast-exceptions)
  
  ## 7. Broadcast Receivers from a Pentesting Perspective
  
  Broadcast Receivers are important when analyzing Android application security because they can expose functionality that other applications may interact with.
  
  During a security assessment, check the following:
  
  - **Exported Receivers:** Can other applications send broadcasts to the receiver?
  - **Permissions:** Does the receiver require appropriate permissions before accepting external broadcasts?
  - **Intent Validation:** Does the application properly validate incoming Intent actions and data?
  - **Sensitive Operations:** Can an external application trigger sensitive functionality through a receiver?
  - **Information Disclosure:** Does the receiver expose sensitive information through its responses or logs?
  
  ### Important Security Note
  
  An exported receiver is not automatically a vulnerability.
  
  The actual risk depends on what the receiver does, whether it validates incoming data, and whether unauthorized applications can trigger sensitive operations.
  
  
  




  </details>



- <details>
    <summary>Content Providers</summary>



  
  
  # Content Providers
  
  ---
  
  ## 1. What is a Content Provider?
  
  A **Content Provider** is an Android application component that manages and exposes application data through a standard interface.
  
  It also acts as an **Interprocess Communication (IPC)** mechanism, allowing applications to share data with other applications in a controlled way.
  
  For example, an application may need to access contacts stored on the device. Instead of accessing another application's database directly, it can use the Content Provider responsible for managing that data.



  <img width="1500" height="683" alt="image" src="https://github.com/user-attachments/assets/afb81baa-c0ff-4e72-bcbd-46d9f4161e2b" />



  Content Providers act as an intermediate layer between applications and their underlying data storage.
  
  The data can be stored in different locations, such as:
  
  - SQLite databases.
  - Internal or external storage.
  - Remote servers.
  
  ## 2. CRUD Operations
  
  Content Providers use the standard CRUD operations to interact with data.
  
  | Operation | Description | Example |
  |---|---|---|
  | Create | Add new data | Add a new contact |
  | Read | Retrieve existing data | Read contact information |
  | Update | Modify existing data | Change a phone number |
  | Delete | Remove existing data | Delete a contact |
  
  These operations provide a consistent way for applications to interact with data without needing to know how it is stored internally.
  
  ## 3. How to Access a Content Provider
  
  Applications typically access Content Providers through the **ContentResolver** class.
  
  The ContentResolver acts as an interface between the application and the appropriate Content Provider.
  
  The process works as follows:
  
  1. An Activity or Fragment requests some data.
  2. The application uses ContentResolver to send the request.
  3. ContentResolver forwards the request to the appropriate Content Provider.
  4. The Content Provider performs the requested operation.
  5. The provider accesses the underlying data storage and returns the result.



  <img width="1500" height="826" alt="image" src="https://github.com/user-attachments/assets/7f8de8a9-5c83-44e8-953e-9f3480de36aa" />



  ### Main Components
  
  | Component | Responsibility |
  |---|---|
  | Activity / Fragment | Initiates the data request |
  | ContentResolver | Sends requests to Content Providers |
  | ContentProvider | Handles data operations |
  | Data Storage | Stores the actual data |
  
  ## 4. Content URI
  
  A **Content URI** is an address used to identify data managed by a Content Provider.
  
  For example:
  
  ```text
  content://user_dictionary/words
  ```
  
  This URI identifies the words table inside Android's User Dictionary Provider.
  
  A Content URI generally contains:
  
  - `content://`: The URI scheme used for Content Providers.
  - Authority: Identifies the Content Provider.
  - Path: Identifies the requested data or resource.
  
  Applications use Content URIs when requesting data through ContentResolver.
  
  ## 5. Querying a Content Provider
  
  Android provides built-in Content Providers, such as the User Dictionary Provider, which manages the user's custom dictionary.
  
  The following example retrieves words and their locales:
  
  ```java
  Cursor cursor = getContentResolver().query(
      UserDictionary.Words.CONTENT_URI,
      projection,
      selectionClause,
      selectionArgs,
      sortOrder
  );
  ```
  
  ### Understanding the Parameters
  
  | Parameter | Description |
  |---|---|
  | `CONTENT_URI` | Identifies the data to query |
  | `projection` | Specifies which columns should be returned |
  | `selectionClause` | Defines the filtering conditions |
  | `selectionArgs` | Provides values for the selection conditions |
  | `sortOrder` | Defines how the results should be sorted |
  
  ### What is a Cursor?
  
  A `Cursor` is an object used to read the rows returned by a database query.
  
  It allows the application to move through the results and retrieve values from individual columns.
  
  ## 6. Creating a Custom Content Provider
  
  To create a custom Content Provider, a class must extend the Android `ContentProvider` class.
  
  Example:
  
  ```java
  public class MyContentProvider extends ContentProvider {
  
      // Initialize the provider
      @Override
      public boolean onCreate() {
          return true;
      }
  
      // Implement the required CRUD methods
  }
  ```
  
  A custom Content Provider typically implements the following methods:
  
  | Method | Purpose |
  |---|---|
  | `query()` | Retrieve data |
  | `insert()` | Add new data |
  | `update()` | Modify existing data |
  | `delete()` | Remove data |
  | `getType()` | Return the MIME type of the requested data |
  | `onCreate()` | Initialize the Content Provider |
  
  These methods define how other components and applications can interact with the provider's data.
  
  ## 7. Declaring a Content Provider in AndroidManifest.xml
  
  A Content Provider must be declared in the application's Manifest file.
  
  Example:
  
  ```xml
  <manifest ...>
  
      <application ...>
  
          <provider
              android:name=".MyContentProvider"
              android:authorities="com.example.myapp.provider"
              android:exported="false" />
  
      </application>
  
  </manifest>
  ```
  
  ### Understanding the Attributes
  
  | Attribute | Description |
  |---|---|
  | `android:name` | Specifies the Content Provider class |
  | `android:authorities` | Defines the unique identifier of the provider |
  | `android:exported` | Controls whether other applications can access the provider directly |
  
  The `authorities` value is used as part of the Content URI.
  
  For example:
  
  ```text
  content://com.example.myapp.provider/users
  ```
  
  ### Understanding android:exported
  
  - `true`: Allows external applications to access the provider, subject to its permissions and access controls.
  - `false`: Prevents external applications from accessing the provider directly.
  
  **Important:** An exported Content Provider is not automatically vulnerable. Its security depends on the permissions, data exposure, and operations it allows.
  
  ## 8. Content Providers from a Pentesting Perspective
  
  Content Providers are important during Android security assessments because they can expose application data and functionality to other applications.
  
  When analyzing an APK, pay attention to the following:
  
  - **Exported Providers:** Check whether external applications can access the provider.
  - **Permissions:** Verify whether appropriate permissions protect sensitive data and operations.
  - **Data Exposure:** Check whether the provider exposes sensitive information.
  - **Unauthorized Modification:** Test whether external applications can insert, update, or delete data without proper authorization.
  - **Input Validation:** Check whether incoming URIs, query parameters, and input values are properly validated.
  
  ### Example Security Scenario
  
  Imagine an application stores user information in a database and exposes a Content Provider to external applications.
  
  If the provider allows external applications to read sensitive user information without proper access controls, this could lead to **Sensitive Information Disclosure**.
  
  Similarly, allowing unauthorized applications to modify or delete important records could result in **Unauthorized Data Modification**.
  
  ## 9. Accessing Content Providers Using ADB
  
  The Android Debug Bridge (ADB) provides a `content` command that can interact with Content Providers from the terminal.
  
  ### Query Data
  
  ```bash
  adb shell content query --uri content://authority/path
  ```
  
  ### Insert Data
  
  ```bash
  adb shell content insert --uri content://authority/path
  ```
  
  ### Update Data
  
  ```bash
  adb shell content update --uri content://authority/path
  ```
  
  ### Delete Data
  
  ```bash
  adb shell content delete --uri content://authority/path
  ```
  
  These commands allow testers to examine how a Content Provider handles different operations.
  
  The actual results depend on the provider's implementation, available data, and required permissions.
  
  








  </details>





- <details>
    <summary>Intents</summary>



  
  
  
  # Intents
  
  ---
  
  ## 1. What is an Intent?
  
  An **Intent** is a messaging object used by Android applications or the Android system to request an action from another application component.
  
  Intents are commonly used to interact with:
  
  - Activities
  - Services
  - Broadcast Receivers
  
  They can also carry data between components.
  
  For example, when an application needs to open another screen, start a background service, or send a broadcast message, it can use an Intent to request that action.
  
  **Important:** An Intent is not a component itself. It is a message that describes an action or request, while Android handles delivering it to the appropriate component.
  
  ## 2. Main Uses of Intents
  
  Intents have three common uses in Android applications.
  
  ### A. Starting an Activity
  
  Intents are commonly used to launch Activities and pass data between them.
  
  
  
  <img width="1500" height="770" alt="image" src="https://github.com/user-attachments/assets/9a1f82cd-eb87-4616-ab60-05219c840c01" />
  
  
  
  
  Example:
  
  ```java
  Intent intent = new Intent(
      this,
      ContactDetailActivity.class
  );
  
  intent.putExtra("contact_id", selectedContactId);
  
  startActivity(intent);
  ```
  
  In this example:
  
  - `new Intent()` creates a new Intent.
  - `this` represents the current Activity context.
  - `ContactDetailActivity.class` specifies the target Activity.
  - `putExtra()` attaches data to the Intent.
  - `startActivity()` requests Android to launch the target Activity.
  
  The target Activity can retrieve the data using:
  
  ```java
  String contactId = getIntent().getStringExtra("contact_id");
  ```
  
  Here, `getIntent()` retrieves the Intent that started the Activity, while `getStringExtra()` reads the value associated with the specified key.
  
  ### B. Starting a Service
  
  Intents can also be used to start Services that perform background operations.
  
  Example:
  
  ```java
  Intent intent = new Intent(this, DownloadService.class);
  
  intent.putExtra("file_url", fileUrl);
  
  startService(intent);
  ```
  
  In this example:
  
  1. An Intent is created with `DownloadService` as its target.
  2. The file URL is attached using `putExtra()`.
  3. `startService()` requests Android to start the Service.
  
  The Service can retrieve the URL from the received Intent and use it to perform the download.
  
  ### C. Sending a Broadcast
  
  Intents can be used to send broadcast messages to notify other components about specific events.
  
  Example:
  
  ```java
  Intent intent = new Intent("com.example.ACTION_BATTERY_LOW");
  
  sendBroadcast(intent);
  ```
  
  This sends a broadcast with a custom action.
  
  Any matching Broadcast Receiver that is registered and allowed to receive the broadcast can handle this event.
  
  ## 3. Types of Intents
  
  There are two main types of Intents:
  
  - Explicit Intents
  - Implicit Intents
  
  ### A. Explicit Intents
  
  An **Explicit Intent** specifies the exact target component that Android should launch or interact with.
  
  The target component is usually identified by its class name.
  
  Example:
  
  ```java
  Intent intent = new Intent(
      this,
      TargetActivity.class
  );
  
  startActivity(intent);
  ```
  
  Here, `TargetActivity.class` directly identifies the Activity we want to launch.
  
  Explicit Intents are commonly used for:
  
  - Navigating between Activities within the same application.
  - Starting a specific Service.
  - Interacting with a known component.
  
  **In simple terms:** We know exactly which component we want to reach.
  
  ### B. Implicit Intents
  
  An **Implicit Intent** does not specify the exact target component.
  
  Instead, it describes the action that should be performed and may include the data associated with that action.
  
  Android then looks for a suitable component that can handle the request.
  
  Example:
  
  ```java
  Intent intent = new Intent(Intent.ACTION_VIEW);
  
  intent.setData(Uri.parse("https://www.example.com"));
  
  startActivity(intent);
  ```
  
  In this example:
  
  - `ACTION_VIEW` specifies that we want to view some data.
  - `setData()` provides the data to be handled.
  - `Uri.parse()` converts the URL string into a URI.
  - `startActivity()` asks Android to find a suitable Activity.
  
  Android may open the URL using an installed web browser.
  
  We do not need to specify the browser's Activity class.
  
  ### Explicit vs. Implicit Intents
  
  | Explicit Intent | Implicit Intent |
  |---|---|
  | Specifies the target component directly | Specifies an action instead of a specific target |
  | The target is already known | Android searches for a suitable component |
  | Commonly used within the same application | Commonly used to interact with other applications |
  | Example: Opening `TargetActivity` | Example: Opening a website in a browser |
  
  **Note:** An Implicit Intent does not necessarily target another application. Android may also resolve it to a suitable component within the same application.
  
  ## 4. Passing Data Using Intent Extras
  
  Intents can carry data between components using key-value pairs called **Extras**.
  
  The `putExtra()` method is used to attach data to an Intent.
  
  Example:
  
  ```java
  Intent intent = new Intent(this, TargetActivity.class);
  
  intent.putExtra("username", "Ahmed");
  intent.putExtra("user_id", 123);
  
  startActivity(intent);
  ```
  
  In this example, we pass two values:
  
  | Key | Value |
  |---|---|
  | `username` | Ahmed |
  | `user_id` | 123 |
  
  The target Activity can retrieve these values:
  
  ```java
  Intent intent = getIntent();
  
  String username = intent.getStringExtra("username");
  
  int userId = intent.getIntExtra("user_id", -1);
  ```
  
  Common methods include:
  
  - `putExtra()`: Adds data to an Intent.
  - `getStringExtra()`: Retrieves a String value.
  - `getIntExtra()`: Retrieves an Integer value.
  - `getBooleanExtra()`: Retrieves a Boolean value.
  
  The default value provided to methods such as `getIntExtra()` is returned when the requested key is not found.
  
  ## 5. Intent Filters
  
  When an Implicit Intent is sent, Android needs to determine which components can handle it.
  
  This is where **Intent Filters** come in.
  
  An Intent Filter is declared in the `AndroidManifest.xml` file and describes the types of Intents a component can handle.
  
  Example:
  
  ```xml
  <activity android:name=".WebActivity">
  
      <intent-filter>
  
          <action android:name="android.intent.action.VIEW" />
  
          <category android:name="android.intent.category.DEFAULT" />
  
          <data android:scheme="https" />
  
      </intent-filter>
  
  </activity>
  ```
  
  ### Understanding the Elements
  
  | Element | Description |
  |---|---|
  | `<intent-filter>` | Defines which Intents the component can handle |
  | `<action>` | Specifies the requested action |
  | `<category>` | Provides additional information about the Intent |
  | `<data>` | Defines the type of data the component can handle |
  
  In this example, the Activity can be considered as a suitable handler for matching `ACTION_VIEW` Intents containing HTTPS data.
  
  **Important:** Having an Intent Filter does not automatically make a component accessible to external applications. External access also depends on the component's `android:exported` configuration and permissions.
  
  ## 6. Intents from a Pentesting Perspective
  
  Intents are important during Android security assessments because they allow components to communicate and trigger application functionality.
  
  A penetration tester can use Intents to understand the application flow and identify possible security weaknesses.
  
  Important areas to investigate include:
  
  - **Exported Components:** Check whether Activities, Services, and Broadcast Receivers are accessible to external applications.
  - **Access Control:** Verify whether sensitive operations require proper authorization.
  - **Intent Extras:** Check whether incoming data is validated before being used.
  - **Authentication Bypass:** Test whether protected Activities or functionality can be accessed without completing the expected authentication flow.
  - **Implicit Intent Handling:** Check how the application handles data received through external Intents.
  
  ### Example: Testing an Activity Using ADB
  
  Suppose an application contains an `AdminActivity`.
  
  We can attempt to launch it directly using ADB:
  
  ```bash
  adb shell am start -n com.example.app/.AdminActivity
  ```
  
  This command asks Android to launch the specified Activity.
  
  If the Activity is accessible to external applications, it may launch successfully.
  
  However, successfully launching an Activity does not automatically mean a vulnerability exists.
  
  We must investigate whether this access allows an unauthorized user to reach protected functionality or sensitive data.
  
  **Security Note:** An Intent is not a vulnerability by itself. Security issues usually occur when an application trusts incoming Intents without properly validating the data or checking access permissions.
  
  








  </details>




- <details>
    <summary>Binders</summary>


  
  
  
  
  # Binders
  
  ---
  
  ## 1. What is Binder?
  
  **Binder** is Android's main Interprocess Communication (IPC) mechanism. It allows different processes to communicate with each other efficiently and securely.
  
  Binder uses a mechanism called **Remote Procedure Call (RPC)**, which allows a client process to call methods on an object located in another process as if the object were local.
  
  For example, imagine an application with two processes:
  
  - **Client Process:** Contains an Activity that requests a calculation.
  - **Remote Process:** Contains a Service that performs the calculation.
  
  Since each process has its own memory space, the Activity cannot directly access objects inside the Service's process.
  
  Binder solves this problem by handling communication between the two processes.
  
  **Important:** A remote process does not necessarily mean a remote server or another device. It can simply be another process running within the same Android application.
  
  ## 2. How Binder Works
  
  Binder allows a client to communicate with a Service running in another process.
  
  The communication process looks like this:
  
  1. The client requests a connection to the Service.
  2. The Service provides a Binder interface.
  3. The client uses this interface to call remote methods.
  4. Binder transfers the request to the Service process.
  5. The Service executes the requested method and returns the result.
  
  For example, the client can call:
  
  ```java
  int result = calculatorService.add(10, 5);
  ```
  
  Although this looks like a normal method call, the method is actually executed inside another process.
  
  Binder handles the communication and returns the result to the client.
  
  ## 3. What is AIDL?
  
  **AIDL (Android Interface Definition Language)** is used to define interfaces for communication between processes.
  
  An AIDL file specifies:
  
  - Method names.
  - Method parameters.
  - Return types.
  
  It acts as a contract between the client and the remote Service.
  
  For example, consider an AIDL file named `ICalculator.aidl`:
  
  ```java
  interface ICalculator {
      int add(int a, int b);
  }
  ```
  
  This interface defines a method called `add()` that:
  
  - Accepts two Integer parameters.
  - Returns an Integer result.
  
  Both the client and the Service use this interface to communicate.
  
  ## 4. Implementing a Binder in a Service
  
  The Service implements the interface defined in the AIDL file.
  
  Example:
  
  ```java
  public class CalculatorService extends Service {
  
      private final ICalculator.Stub binder =
          new ICalculator.Stub() {
  
              @Override
              public int add(int a, int b) {
                  return a + b;
              }
          };
  
      @Override
      public IBinder onBind(Intent intent) {
          return binder;
      }
  }
  ```
  
  ### Understanding the Code
  
  **1. Extending Service**
  
  ```java
  public class CalculatorService extends Service
  ```
  
  Creates a Service named `CalculatorService` that will provide the calculation functionality.
  
  **2. ICalculator.Stub**
  
  ```java
  private final ICalculator.Stub binder =
      new ICalculator.Stub() {
  ```
  
  When Android processes an AIDL interface, it generates supporting code, including a class called `Stub`.
  
  The Stub is implemented on the Service side. It receives incoming method calls and connects them to the actual method implementations.
  
  **3. Implementing the Method**
  
  ```java
  @Override
  public int add(int a, int b) {
      return a + b;
  }
  ```
  
  This is the actual implementation of the `add()` method.
  
  **4. onBind()**
  
  ```java
  @Override
  public IBinder onBind(Intent intent) {
      return binder;
  }
  ```
  
  Android calls `onBind()` when a client binds to the Service.
  
  The method returns the Binder object that the client will use to communicate with the Service.
  
  ## 5. Connecting the Client to the Service
  
  Now that the Service is ready, the client needs to establish a connection to it.
  
  Android provides an interface called `ServiceConnection` to monitor the connection.
  
  Example:
  
  ```java
  private ServiceConnection serviceConnection =
      new ServiceConnection() {
  
          @Override
          public void onServiceConnected(
              ComponentName name,
              IBinder service
          ) {
  
              calculatorService =
                  ICalculator.Stub.asInterface(service);
  
              performCalculations();
          }
  
          @Override
          public void onServiceDisconnected(ComponentName name) {
              calculatorService = null;
          }
      };
  ```
  
  ### Understanding the Important Parts
  
  **ServiceConnection**
  
  An interface used to monitor the connection between the client and the Service.
  
  It provides important callbacks:
  
  - `onServiceConnected()`: Called when the connection is successfully established.
  - `onServiceDisconnected()`: Called when the connection is unexpectedly lost.
  
  **IBinder**
  
  ```java
  IBinder service
  ```
  
  Represents the Binder interface returned by the Service through `onBind()`.
  
  **Stub.asInterface()**
  
  ```java
  calculatorService =
      ICalculator.Stub.asInterface(service);
  ```
  
  Converts the received `IBinder` reference into the AIDL interface that the client can use.
  
  This allows the client to call the methods defined in `ICalculator`.
  
  ## 6. Binding to the Service
  
  The client uses `bindService()` to establish a connection with the Service.
  
  Example:
  
  ```java
  Intent intent = new Intent();
  
  intent.setComponent(
      new ComponentName(
          "com.example.calculatorservice",
          "com.example.calculatorservice.CalculatorService"
      )
  );
  
  bindService(
      intent,
      serviceConnection,
      Context.BIND_AUTO_CREATE
  );
  ```
  
  ### Understanding the Code
  
  **ComponentName**
  
  Specifies the package name and class name of the target Service.
  
  **bindService()**
  
  Requests Android to establish a connection between the client and the Service.
  
  It accepts three main parameters:
  
  | Parameter | Description |
  |---|---|
  | `intent` | Identifies the target Service |
  | `serviceConnection` | Monitors the connection status |
  | `BIND_AUTO_CREATE` | Requests Android to create the Service if it is not already running |
  
  When the connection is established, Android calls `onServiceConnected()`.
  
  ## 7. Calling Remote Methods
  
  After the connection is established, the client can call methods defined in the AIDL interface.
  
  Example:
  
  ```java
  private void performCalculations() {
  
      if (calculatorService == null) {
          return;
      }
  
      try {
  
          int result = calculatorService.add(10, 5);
  
      } catch (RemoteException e) {
          e.printStackTrace();
      }
  }
  ```
  
  The following line is the most important part:
  
  ```java
  int result = calculatorService.add(10, 5);
  ```
  
  Although it looks like a normal method call, the execution happens inside the remote Service process.
  
  The communication works as follows:
  
  1. The client calls `add(10, 5)`.
  2. Binder transfers the request to the Service process.
  3. The Service executes the method.
  4. The result is returned to the client.
  
  The result is:
  
  ```text
  15
  ```
  
  ### Why is RemoteException Used?
  
  Communication between different processes can fail.
  
  For example, the remote process might stop unexpectedly.
  
  For this reason, AIDL method calls can throw `RemoteException`, which should be handled by the client.
  
  **Important:** Synchronous AIDL calls wait for the remote method to return. Slow operations can block the calling thread, so they should not be performed on the main UI thread.
  
  ## 8. Declaring a Separate Process in AndroidManifest.xml
  
  Binder itself is not declared directly in the Manifest because it is part of the Service implementation.
  
  However, if a Service needs to run in a separate process, we can use the `android:process` attribute.
  
  Example:
  
  ```xml
  <service
      android:name=".MyService"
      android:process=":remote" />
  ```
  
  This tells Android to run the Service in a separate process instead of the application's default process.
  
  The `:remote` value represents a private process name associated with the application.
  
  **Note:** The `android:process` attribute is not required to use Binder. Binder can also be used for communication between components in the same process. It is included here to demonstrate cross-process communication.
  
  ## 9. Binder from a Pentesting Perspective
  
  Binder is important in Android security testing because it allows applications and processes to interact with remote Services and invoke their methods.
  
  During a security assessment, pay attention to the following:
  
  - **Exposed Services:** Check whether external applications can access the Service.
  - **Permissions:** Verify whether appropriate permissions protect sensitive operations.
  - **Access Control:** Check whether the Service verifies the caller's identity and permissions before executing sensitive methods.
  - **Input Validation:** Verify whether incoming parameters are properly validated.
  - **Sensitive Methods:** Look for methods that expose private information or perform sensitive operations.
  
  ### Example Security Scenario
  
  Imagine an application exposes a remote Service with the following AIDL interface:
  
  ```java
  interface IUserService {
      String getUserData();
      boolean isAdmin();
      void deleteAccount();
  }
  ```
  
  If an external application can access this Service and call `deleteAccount()` without proper authorization, it could lead to **Unauthorized Account Deletion**.
  
  However, the existence of a Binder interface or an accessible Service does not automatically indicate a vulnerability.
  
  The actual risk depends on the Service's permissions, access controls, and method implementations.
  
  







  </details>

  

- <details>
    <summary>Deep Links</summary>




  
  
  # Deep Links
  
  ---
  
  ## 1. What Are Deep Links?
  
  A **Deep Link** is a URL that allows users to navigate directly to specific content or screens inside a mobile application.
  
  For example, imagine a shopping application that contains a product called `CPU`.
  
  Instead of opening the application and searching for the product manually, a user can tap the following link:
  
  ```text
  app://myapp/products/cpu
  ```
  
  Android can open the application and navigate directly to the corresponding product page.
  
  Deep Links are commonly used in websites, emails, and advertisements to connect external links with specific application features.
  
  There are two main types of Deep Links:
  
  - Standard Deep Links
  - Android App Links
  
  ---
  
  ## 2. Standard Deep Links
  
  Standard Deep Links use custom URL schemes to open specific application components.
  
  For example:
  
  ```text
  app://myapp/products/cpu
  ```
  
  This URL contains three main parts:
  
  | Component | Value | Description |
  |---|---|---|
  | Scheme | `app` | Defines the URL protocol. |
  | Host | `myapp` | Identifies the URL host. |
  | Path | `/products/cpu` | Identifies the requested content. |
  
  ### Configuring a Deep Link
  
  To make an Android application handle this URL, we need to configure an Intent Filter inside `AndroidManifest.xml`.
  
  ```xml
  <activity android:name=".ProductsActivity">
  
      <intent-filter>
          <action android:name="android.intent.action.VIEW" />
  
          <category android:name="android.intent.category.DEFAULT" />
          <category android:name="android.intent.category.BROWSABLE" />
  
          <data
              android:scheme="app"
              android:host="myapp"
              android:pathPrefix="/products/" />
  
      </intent-filter>
  
  </activity>
  ```
  
  **Explanation:**
  
  - `android:name`: Specifies the Activity that handles the incoming link.
  - `ACTION_VIEW`: Indicates that the Activity can display the requested content.
  - `DEFAULT`: Allows the Activity to handle matching implicit Intents.
  - `BROWSABLE`: Allows the Activity to be opened through links from browsers and other applications.
  - `android:scheme`: Defines the required URL scheme.
  - `android:host`: Defines the required URL host.
  - `android:pathPrefix`: Matches URLs whose paths start with the specified prefix.
  
  With this configuration, Android can match URLs such as:
  
  ```text
  app://myapp/products/cpu
  app://myapp/products/keyboard
  ```
  
  ### Handling Incoming Deep Links
  
  After configuring the Intent Filter, the Activity needs to process the incoming Intent and extract the requested information.
  
  ```java
  public class ProductActivity extends AppCompatActivity {
  
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.activity_planet);
  
          Intent intent = getIntent();
  
          String action = intent.getAction();
          Uri data = intent.getData();
  
          if (Intent.ACTION_VIEW.equals(action) && data != null) {
  
              String productName = data.getLastPathSegment();
  
              if (productName.equals("cpu")) {
                  // Retrieve and display product information.
              }
          }
      }
  }
  ```
  
  **Understanding the code:**
  
  1. `getIntent()` retrieves the Intent that started the Activity.
  2. `getAction()` retrieves the Intent action.
  3. `getData()` retrieves the URL passed through the Intent.
  4. `getLastPathSegment()` extracts the last part of the URL path.
  
  For the following URL:
  
  ```text
  app://myapp/products/cpu
  ```
  
  The result of:
  
  ```java
  data.getLastPathSegment();
  ```
  
  will be:
  
  ```text
  cpu
  ```
  
  The application can then use this value to identify and display the requested product.
  
  ---
  
  ## 3. Security Risks of Standard Deep Links
  
  One important security issue with custom URL schemes is that Android does not verify ownership of custom schemes.
  
  For example, a legitimate application might register:
  
  ```text
  app://myapp/products/cpu
  ```
  
  A malicious application can also register an Intent Filter using the same scheme and host.
  
  This can create a conflict between applications when Android tries to resolve the link. Depending on the device and user settings, Android may display an application chooser or use a selected handler.
  
  **Potential security risks include:**
  
  - A malicious application may receive links intended for another application.
  - Sensitive information included in URLs may be exposed to an untrusted application.
  - Users may be redirected to a fake application that imitates the legitimate one.
  
  This is why Android App Links are generally preferred when handling links associated with a website domain.
  
  ---
  
  ## 4. Android App Links
  
  Android App Links are a more secure form of Deep Linking that use verified HTTPS domains instead of custom URL schemes.
  
  For example:
  
  ```text
  https://www.myapp.com/products/cpu
  ```
  
  The corresponding Intent Filter looks like this:
  
  ```xml
  <activity android:name=".ProductsActivity">
  
      <intent-filter android:autoVerify="true">
  
          <action android:name="android.intent.action.VIEW" />
  
          <category android:name="android.intent.category.DEFAULT" />
          <category android:name="android.intent.category.BROWSABLE" />
  
          <data
              android:scheme="https"
              android:host="www.myapp.com"
              android:pathPrefix="/products/" />
  
      </intent-filter>
  
  </activity>
  ```
  
  Notice the following changes:
  
  - The scheme is now `https`.
  - The host is the actual website domain.
  - `android:autoVerify="true"` requests automatic domain verification.
  
  ### How Does Domain Verification Work?
  
  Android verifies the relationship between the application and the website using a file called:
  
  ```text
  assetlinks.json
  ```
  
  The website owner must host this file at:
  
  ```text
  https://www.myapp.com/.well-known/assetlinks.json
  ```
  
  The file contains information that connects the website domain to the Android application, including:
  
  - The application package name.
  - The SHA-256 fingerprint of the application's signing certificate.
  
  Android uses this information to verify that the application is authorized to handle links associated with that domain.
  
  ### What Happens When a User Opens an App Link?
  
  - If the application is installed and domain verification succeeds, Android can open the link directly inside the application.
  - If the application is not installed, the URL can open in a web browser, where the website can provide access to the content or direct the user to the application store.
  - Other applications cannot normally claim the verified domain's App Links.
  
  Android App Links are supported starting with Android 6.0 (API level 23).
  
  **Important:** Domain verification does not automatically make the application secure. The application must still validate incoming data and enforce proper authorization.
  
  ---
  
  ## 5. Security Risks in Android App Links
  
  Even when an application uses verified Android App Links, improper input handling can still introduce security vulnerabilities.
  
  Consider the following URL:
  
  ```text
  https://www.myapp.com/home?uid=50&token=ABC123
  ```
  
  It contains two query parameters:
  
  - `uid`: Identifies a user.
  - `token`: Represents an authentication-related value.
  
  Imagine that the application trusts these parameters without properly validating them.
  
  An attacker might create a modified URL:
  
  ```text
  https://www.myapp.com/home?uid=100&token=ATTACKER_VALUE
  ```
  
  If the application relies on the supplied values instead of performing proper authentication and authorization checks, this could lead to unauthorized access to another user's information.
  
  ### Security Recommendations
  
  - Validate all incoming URL parameters.
  - Never trust user IDs or authorization values supplied through a Deep Link.
  - Verify authentication and authorization on the backend.
  - Avoid placing passwords, access tokens, or other sensitive information in URLs.
  - Ensure that users can only access resources they are authorized to access.
  
  ---
  
  ## 6. Deep Links in Android Pentesting
  
  Deep Links are an important part of Android application security testing because they provide an entry point through which external applications and websites can interact with an application.
  
  ### Step 1: Inspect AndroidManifest.xml
  
  Look for Intent Filters containing:
  
  ```xml
  <intent-filter>
      <action android:name="android.intent.action.VIEW" />
  
      <category android:name="android.intent.category.BROWSABLE" />
  
      <data ... />
  
  </intent-filter>
  ```
  
  Pay attention to:
  
  - Activities that handle Deep Links.
  - Registered URL schemes and hosts.
  - Allowed URL paths.
  - Whether the Activity is exported.
  - Whether the application uses custom schemes or verified App Links.
  
  ### Step 2: Analyze the Application Code
  
  Use JADX to inspect how incoming Intents and URLs are processed.
  
  Look for methods such as:
  
  ```java
  getIntent()
  getData()
  getQueryParameter()
  getLastPathSegment()
  ```
  
  Check whether the application properly validates the received values before using them.
  
  ### Step 3: Test Deep Links Using ADB
  
  You can manually send a Deep Link to the application using ADB:
  
  ```bash
  adb shell am start \
    -a android.intent.action.VIEW \
    -d "app://myapp/products/cpu"
  ```
  
  This allows you to test how the application handles incoming URLs.
  
  ### Step 4: Test Input Validation
  
  Try different values in:
  
  - URL path segments.
  - Query parameters.
  - User IDs.
  - Authentication tokens.
  - External URLs.
  
  Check whether unexpected input can cause unauthorized access, expose sensitive information, or trigger unintended application functionality.
  
  **Note:** Successfully opening an exported Activity or triggering a Deep Link does not automatically indicate a vulnerability. You must identify and demonstrate a security impact.
  
  ---
  
  ## 7. Standard Deep Links vs. Android App Links
  
  | Feature | Standard Deep Links | Android App Links |
  |---|---|---|
  | URL Scheme | Custom scheme | HTTPS |
  | Domain Verification | Not supported | Supported |
  | Domain Ownership | Not verified | Verified through `assetlinks.json` |
  | Application Conflicts | Possible | Reduced after successful verification |
  | Security | Depends on implementation | Better domain association |
  
  ---
  
  














  </details>






  
</details>





---









<details>
  <summary>Setting Up The Testing Environment</summary>





- <details>
    <summary>Android Emulators</summary>


  
  # Android Emulators
  
  ---
  
  ## 1. What Is an Android Emulator?
  
  An **Android Emulator** is a software tool that simulates an Android device on a computer. It allows users to run Android applications without needing a physical device.
  
  Emulators are commonly used for:
  
  - Android application development.
  - Application testing and debugging.
  - Testing applications on different Android versions.
  - Simulating device features such as GPS, camera, sensors, and phone calls.
  - Android application security testing.
  
  ### Why Are Emulators Important for Pentesting?
  
  Android emulators provide a controlled environment for testing mobile applications.
  
  They allow penetration testers to:
  
  - Install and analyze APK files.
  - Test application components and permissions.
  - Examine application behavior.
  - Test different Android versions.
  - Use tools such as ADB and Frida.
  - Access application data when the emulator supports root access.
  
  Using an emulator also reduces the need for multiple physical Android devices.
  
  ---
  
  ## 2. CPU Architectures
  
  Most physical Android devices use ARM-based CPU architectures:
  
  - ARM
  - ARM64
  
  However, Android emulators commonly use x86 or x86_64 system images for better compatibility and performance on desktop computers.
  
  | Physical Android Devices | Android Emulators |
  |---|---|
  | ARM | x86 |
  | ARM64 | x86_64 |
  
  ### Why Does Architecture Matter?
  
  CPU architecture can affect application compatibility, especially when an application contains native libraries.
  
  For example, an APK may contain the following directories:
  
  ```text
  lib/
  ├── arm64-v8a/
  ├── armeabi-v7a/
  ├── x86/
  └── x86_64/
  ```
  
  Each directory contains native libraries compiled for a specific CPU architecture.
  
  If an application does not include a compatible native library, some features may fail to work on the emulator.
  
  **Pentesting Note:** Exploits and vulnerabilities involving native code may behave differently between emulators and physical devices. Therefore, important findings should be verified on real hardware when possible.
  
  ---
  
  ## 3. Android Studio AVD
  
  **AVD stands for Android Virtual Device.**
  
  It is a feature included in Android Studio that allows us to create and run virtual Android devices.
  
  Each AVD contains a configuration that defines the characteristics of the virtual device, such as:
  
  - Device model.
  - Android version.
  - API Level.
  - CPU architecture.
  - Screen size and resolution.
  - System Image.
  
  Android Studio provides a tool called **Device Manager** to create, configure, start, and manage AVDs.
  
  ---
  
  ## 4. Creating an Android Virtual Device
  
  The following steps explain how to create an AVD using Android Studio.
  
  ### Step 1: Open Device Manager
  
  Open Android Studio and navigate to:
  
  ```text
  Tools → Device Manager
  ```
  
  The Device Manager window will display the available virtual devices.
  
  
  <img width="1510" height="515" alt="image" src="https://github.com/user-attachments/assets/291e9d64-27ad-4580-aada-79034156445a" />

  
  
  
  ### Step 2: Create a New Device
  
  Click:
  
  ```text
  Create Device
  ```
  
  Choose a hardware profile from the available devices, such as:
  
  - Pixel 3a XL
  - Pixel 4
  - Pixel 4 XL
  - Nexus 5X
  
  A **Hardware Profile** defines the device's characteristics, including screen size, resolution, and other hardware properties.
  
  
  <img width="1377" height="856" alt="image" src="https://github.com/user-attachments/assets/13f77751-0134-4454-a79d-9d7be788bdb2" />
  
  
  
  
  ### Step 3: Select a System Image
  
  After selecting a hardware profile, choose a System Image.
  
  A **System Image** contains the Android operating system that the virtual device will run.
  
  It determines important properties such as:
  
  - Android version.
  - API Level.
  - CPU architecture.
  - Available Google services.
  
  For example:
  
  ```text
  Android Version: Tiramisu
  API Level: 33
  Architecture: x86_64
  Image Type: Google APIs
  ```
  
  
  <img width="995" height="671" alt="image" src="https://github.com/user-attachments/assets/92810cc6-763c-42e0-bdae-65b84ed7d22d" />
  
  
  
  #### Understanding API Levels
  
  An API Level identifies the Android platform version and the APIs available to applications.
  
  For example:
  
  | Android Version | API Level |
  |---|---:|
  | Android 13 (Tiramisu) | 33 |
  | Android 14 (Upside Down Cake) | 34 |
  | Android 15 (Vanilla Ice Cream) | 35 |
  
  Testing applications on different API Levels helps identify compatibility issues and version-specific security behavior.
  
  ### Step 4: Google APIs vs. Google Play Images
  
  Android Studio provides different types of system images.
  
  **Google APIs:**
  
  - Includes Google APIs and Google Play Services.
  - Does not necessarily include the Google Play Store.
  - Some images support root access through ADB.
  
  **Google Play:**
  
  - Includes Google Play Services.
  - Includes the Google Play Store.
  - Official Play Store images are signed with release keys and generally do not support the usual ADB root workflow.
  
  **Why Is Root Access Important?**
  
  Root access can help penetration testers inspect protected application data and directories, such as:
  
  ```text
  /data/data/com.example.app/
  ```
  
  This can be useful when analyzing:
  
  - Shared preferences.
  - SQLite databases.
  - Internal application files.
  - Cached data.
  - Application configuration.
  
  **Note:** Root support depends on the selected system image. Do not assume that every Google APIs image supports root automatically.
  
  ### Step 5: Configure the AVD
  
  After selecting the System Image, configure the virtual device.
  
  Example:
  
  ```text
  AVD Name: Pixel 4 API 33
  Device: Pixel 4
  System: Tiramisu x86_64
  Orientation: Portrait
  ```
  
  
  <img width="1375" height="858" alt="image" src="https://github.com/user-attachments/assets/dc5b9466-9c58-4b02-92c7-412120ec2473" />
  
  
  
  The AVD Name is simply the name used to identify the virtual device.
  
  Click **Finish** to create it.
  
  ### Step 6: Start the Emulator
  
  Return to Device Manager and click the Play button next to the newly created AVD.
  
  
  <img width="831" height="368" alt="image" src="https://github.com/user-attachments/assets/a0247348-879f-4ff7-ba8b-ee7c21dd5f51" />
  
  
  
  
  Android will start inside an emulator window, allowing us to interact with it like a physical device.
  
  
  <img width="1727" height="1067" alt="image" src="https://github.com/user-attachments/assets/0a8f1904-6876-4663-a7d6-ac03f29e268d" />
  
  
  
  ---
  
  ## 5. Controlling the Emulator Using ADB
  
  After starting the emulator, we can interact with it through the Android Debug Bridge (ADB).
  
  ### Open `CMD` > List Connected Devices
  
  ```bash
  adb devices
  ```
  
  Example output:
  
  ```text
  List of devices attached
  emulator-5554    device
  ```
  
  <img width="685" height="192" alt="image" src="https://github.com/user-attachments/assets/43041df1-8ed5-4f7e-a99c-ddee262eb1c3" />
  
  
  
  The output confirms that the emulator is connected.
  
  ### Open an Android Shell 
  
  ```bash
  adb shell
  ```
  
  <img width="1381" height="277" alt="image" src="https://github.com/user-attachments/assets/2983f4f2-b45d-4ca0-a6ee-4ec56ea24c1a" />
  
  
  This opens a command-line shell inside the Android device.
  
  ### Check the Android Version
  
  ```bash
  adb shell getprop ro.build.version.release
  ```
  
  ### Check the API Level
  
  ```bash
  adb shell getprop ro.build.version.sdk
  ```
  
  ### Try to Restart ADB with Root Privileges
  
  ```bash
  adb root
  ```
  
  If the selected system image supports root access, ADB will restart its daemon with root privileges.
  
  Otherwise, you may receive an error such as:
  
  ```text
  adbd cannot run as root in production builds
  ```
  
  This means the current Android build does not allow ADB to run as root.
  
  ---
  
  ## 6. Other Android Emulators
  
  Android Studio AVD is not the only available emulator. Several alternatives provide different features.
  
  | Emulator | Main Features |
  |---|---|
  | Corellium | Android and iOS virtualization, advanced debugging, and snapshots. |
  | Genymotion | Multiple Android versions, GPS, camera, and sensor simulation. |
  | BlueStacks | User-friendly interface, gaming support, and multiple instances. |
  | NoxPlayer | Android emulation, keyboard mapping, and virtual location features. |
  | MEmu Play | Multiple Android versions and multi-instance support. |
  | LDPlayer | Gaming-focused emulation and customizable performance settings. |
  
  Some of these tools are mainly designed for gaming, while others provide features useful for application development and security testing.
  
  For this module, we will focus on **Android Studio AVD**.
  
  ---
  
  ## 7. Running an Emulator Inside a Virtual Machine
  
  Running an Android Emulator inside another Virtual Machine is generally not recommended because it can cause performance problems.
  
  This is related to a concept called **Nested Virtualization**.
  
  Nested Virtualization means running a virtual machine inside another virtual machine.
  
  For example:
  
  ```text
  Physical Computer
      |
      └── Virtual Machine
              |
              └── Android Emulator
  ```
  
  This setup may cause:
  
  - Slow emulator performance.
  - Hardware acceleration problems.
  - Higher resource consumption.
  - Emulator startup issues.
  
  Whenever possible, it is better to run Android Studio and its emulator directly on the host machine.
  
  
  




  </details>





- <details>
    <summary>Android Debug Bridge</summary>


  
  
  
  # Android Debug Bridge (ADB)
  
  ---
  
  ## 1. What is ADB?
  
  **Android Debug Bridge (ADB)** is a command-line tool that allows a computer to communicate with an Android device or emulator.
  
  It is commonly used by Android developers and security testers to interact with Android devices.
  
  With ADB, we can:
  
  - Install and uninstall applications.
  - Access the Android shell.
  - Transfer files between the computer and the device.
  - View application and system logs.
  - Debug and test Android applications.
  - Inspect the device environment.
  
  ## 2. How ADB Works
  
  ADB consists of three main components:
  
  ### ADB Client
  
  The client runs on the computer and receives commands from the terminal.
  
  For example:
  
  ```bash
  adb devices
  ```
  
  ### ADB Server
  
  The server runs in the background on the computer. It manages communication between ADB clients and connected Android devices.
  
  By default, the ADB server listens on TCP port `5037`.
  
  ### ADB Daemon (adbd)
  
  The daemon runs on the Android device or emulator. It receives commands from the ADB server and executes them on the device.
  
  ### Communication Flow
  
  ```text
  ADB Client
      |
      v
  ADB Server (Host)
      |
      v
  ADB Daemon (Android Device)
      |
      v
  Command Execution
  ```
  
  ## 3. Installing ADB
  
  ADB is included in the Android SDK Platform Tools.
  
  You can install it using the following methods:
  
  **Linux (Debian-based):**
  
  ```bash
  sudo apt-get install adb
  ```
  
  **macOS:**
  
  ```bash
  brew install android-platform-tools
  ```
  
  **Windows:**
  
  You can install Android SDK Platform Tools through Android Studio or download them separately from the official Android developer website.
  
  Make sure the `platform-tools` directory is added to your system PATH so you can run `adb` from any terminal.
  
  ## 4. Basic ADB Commands
  
  ### Start the ADB Server
  
  ```bash
  adb start-server
  ```
  
  Starts the ADB server on the computer.
  
  ### Stop the ADB Server
  
  ```bash
  adb kill-server
  ```
  
  Stops the background ADB server.
  
  ### List Connected Devices
  
  ```bash
  adb devices
  ```
  
  Displays connected Android devices and emulators.
  
  Example output:
  
  ```text
  List of devices attached
  emulator-5554    device
  ```
  
  The `device` state means the device is connected and available for ADB commands.
  
  ### Open the Android Shell
  
  ```bash
  adb shell
  ```
  
  Opens a command-line shell inside the Android device.
  
  You can then execute commands directly on the device.
  
  For example:
  
  ```bash
  ls -l /sdcard/
  ```
  
  Lists files and directories inside the device's shared storage.
  
  <img width="1151" height="413" alt="image" src="https://github.com/user-attachments/assets/5ee4dd78-d7a4-4f0b-a6a3-a55a7f057c85" />
  
  
  
  ### Check the Current User
  
  ```bash
  adb shell whoami
  ```
  
  Displays the user running the Android shell.
  
  Common results:
  
  - `shell`: The command is running with the standard ADB shell user.
  - `root`: The command is running with root privileges.
  
  ### Restart ADB Daemon as Root
  
  ```bash
  adb root
  ```
  
  Attempts to restart the ADB daemon with root privileges.
  
  This works only on Android builds that support root ADB access. Many production and Google Play emulator images do not allow it.
  
  <img width="677" height="141" alt="image" src="https://github.com/user-attachments/assets/d2d6a2c8-30fa-4d41-86d2-784fb3ba1d9c" />
  
  
  
  You can verify the result using:
  
  ```bash
  adb shell whoami
  ```
  
  <img width="702" height="186" alt="image" src="https://github.com/user-attachments/assets/d5ac4500-ec9c-412b-bdca-9e798099ff0b" />
  
  
  
  ## 5. Installing Applications
  
  ADB allows us to install APK files directly from the computer.
  
  ```bash
  adb install myapp.apk
  ```
  
  Installs `myapp.apk` on the connected device.
  
  This is useful when testing an APK without manually transferring it to the device.
  
  ## 6. Transferring Files
  
  ADB supports transferring files in both directions.
  
  ### Push: Computer to Android
  
  ```bash
  adb push ./myapp.apk /sdcard/Download/
  ```
  
  Copies the APK from the computer to the Android device.
  
  ### Pull: Android to Computer
  
  ```bash
  adb pull /sdcard/Download/myapp.apk .
  ```
  
  Copies the APK from the Android device to the current directory on the computer.
  
  ## 7. Viewing Logs
  
  ADB provides access to Android system and application logs through `logcat`.
  
  ```bash
  adb logcat
  ```
  
  Displays real-time logs from the Android device.
  
  This can help developers and security testers understand application behavior, identify errors, and investigate unexpected activity.
  
  ## 8. Connecting a Physical Android Device
  
  To connect a real Android device using USB:
  
  1. Open **Settings** on your Android device.
  2. Enable **Developer Options**.
  3. Enable **USB Debugging**.
  4. Connect the device to your computer using a USB cable.
  5. Approve the USB debugging authorization prompt on the device.
  6. Run:
  
  ```bash
  adb devices
  ```
  
  If the connection is successful, your device should appear in the output.
  
  Only authorize computers you trust, and disable USB debugging when it is no longer needed.
  
  ## 9. ADB and Android Security Testing
  
  ADB is an important tool in Android application security testing.
  
  It helps security testers interact with applications and inspect the Android environment.
  
  Common security testing activities include:
  
  - Installing and testing APK files.
  - Accessing the Android shell.
  - Inspecting application behavior through `logcat`.
  - Transferring files for analysis.
  - Checking application data and permissions when access is available.
  - Testing application behavior on different emulator configurations.
  
  For example, a tester can use ADB to install an application and then inspect its behavior while performing dynamic analysis.
  
  ## 10. Useful Commands Summary
  
  | Command | Description |
  |---|---|
  | `adb start-server` | Starts the ADB server. |
  | `adb kill-server` | Stops the ADB server. |
  | `adb devices` | Lists connected devices. |
  | `adb shell` | Opens the Android shell. |
  | `adb shell whoami` | Shows the current Android shell user. |
  | `adb root` | Attempts to restart the daemon with root privileges. |
  | `adb install app.apk` | Installs an APK. |
  | `adb push local remote` | Transfers a file to Android. |
  | `adb pull remote local` | Transfers a file from Android. |
  | `adb logcat` | Displays Android logs. |
  
  ---
  
  ---

  # Solution of the questions 
  
  ## **`install the application`**
  
  ```
  adb install "C:\Users\Dell\Downloads\myapp.apk"
  ```
  
  
  <img width="975" height="182" alt="image" src="https://github.com/user-attachments/assets/25a4b3a3-96fa-4bc5-9845-5930c6377e32" />
  
  ## you will found it on emulator :
  
  <img width="510" height="797" alt="image" src="https://github.com/user-attachments/assets/ee51c0cc-d28d-4229-9595-db09f091ced7" />
  
  
  ## find the flag
  
  
  ```
  cat /sdcard/Download/flag.txt
  ```
  
  <img width="832" height="177" alt="image" src="https://github.com/user-attachments/assets/ab56d0a3-ece9-41f3-b939-797bf65da080" />
  
  
  ## read **`/data/data/com.hackthebox.myapp/files/flag.txt`**
  
  ```
  cat /data/data/com.hackthebox.myapp/files/flag.txt
  ```
  
  <img width="1062" height="262" alt="image" src="https://github.com/user-attachments/assets/12802f51-4306-4cd8-8680-9f0a14f8d64e" />
  
  > ## i got `adbd cannot run as root in production builds` because Pixel 8 not rooted so if you want to read flag you must download rooted AVD :
  
  
  <img width="1442" height="863" alt="image" src="https://github.com/user-attachments/assets/468f86db-1204-42e6-979f-d0a4185f65cd" />
  
  
  ## after download it you can be root :
  
  ```
  adb root
  cat /data/data/com.hackthebox.myapp/files/flag.txt
  ```
  
  > ## or use this repo to make pixel 8 rooted [rootAVD](https://github.com/newbit1/rootAVD) 







  </details>




- <details>
    <summary>Application Penetration Testing - Methodology and Tools</summary>




  
  
  
  # Android Application Penetration Testing – Methodology and Tools
  
  ---
  
  ## 1. Introduction
  
  **Android Application Penetration Testing** is the process of evaluating an Android application's security by simulating real-world attack scenarios.
  
  The main goal is to identify security vulnerabilities before attackers can exploit them.
  
  Android applications may handle sensitive information such as:
  
  - User credentials.
  - Personal information.
  - Financial data.
  - Authentication tokens.
  - Local databases and files.
  
  A structured testing methodology helps security testers identify vulnerabilities, understand their impact, and recommend suitable fixes.
  
  ## 2. Penetration Testing Methodology
  
  A typical Android application penetration test consists of five main stages.
  
  ### 2.1 Planning and Environment Setup
  
  Before starting the assessment, we need to prepare the testing environment and define the scope.
  
  **Main objectives:**
  
  - Define the scope and objectives of the penetration test.
  - Obtain permission from the application owner or organization.
  - Prepare the required tools, operating systems, and Android emulators.
  
  For example, we may need an Android emulator, ADB, JADX, APKTool, Burp Suite, and Frida.
  
  ### 2.2 Enumeration and Information Gathering
  
  In this stage, we collect information about the application to understand how it works and how it is structured.
  
  **Main objectives:**
  
  - Understand the application's architecture.
  - Explore its functionality and features.
  - Identify the technologies and frameworks it uses.
  - Enumerate local data stored by the application.
  
  For example, we may inspect local databases, configuration files, and other data created by the application.
  
  This information helps us identify potential attack surfaces before starting deeper analysis.
  
  ### 2.3 Static Analysis
  
  **Static Analysis** means examining an application without running it.
  
  The goal is to understand its internal structure, source code, configuration, and potential security weaknesses.
  
  **Main objectives:**
  
  - Review the `AndroidManifest.xml` file.
  - Examine application components and permissions.
  - Analyze the application's source code.
  - Inspect native libraries and third-party dependencies.
  - Identify potentially insecure configurations and coding practices.
  
  Common tools include:
  
  - **JADX:** Converts DEX code into Java-like pseudocode, making application logic easier to understand.
  - **APKTool:** Decodes APK resources and provides Smali code for analysis and modification.
  - **Ghidra:** Analyzes native binaries, including C/C++ shared libraries (`.so` files).
  
  ### 2.4 Dynamic Analysis
  
  **Dynamic Analysis** means examining an application while it is running.
  
  Unlike Static Analysis, this approach allows us to observe the application's actual behavior during execution.
  
  **Main objectives:**
  
  - Monitor application behavior at runtime.
  - Inspect local files and data created while using the application.
  - Perform dynamic instrumentation to inspect or modify application behavior.
  - Intercept and analyze network traffic.
  - Test authentication, data transmission, and server-side functionality.
  
  Common activities include:
  
  **Runtime Monitoring**
  
  Use ADB and Logcat to observe application logs and behavior.
  
  **Local Storage Inspection**
  
  Check files, databases, and other data generated by the application during runtime.
  
  **Dynamic Instrumentation**
  
  Use Frida to hook methods, inspect runtime values, and modify application behavior during execution.
  
  **Network Traffic Analysis**
  
  Use Burp Suite to intercept and analyze HTTP/HTTPS requests and responses.
  
  This helps identify potential issues such as authentication bypass, insecure data transmission, and server-side vulnerabilities.
  
  ### 2.5 Documenting and Reporting
  
  After completing the assessment, all findings should be documented in a clear and organized report.
  
  **Main objectives:**
  
  - Describe each identified vulnerability.
  - Document the steps required to reproduce it.
  - Provide evidence or a Proof of Concept (PoC).
  - Explain the potential impact and associated risks.
  - Recommend suitable remediation steps.
  
  A good report helps developers understand the problem and fix it effectively.
  
  ---
  
  ## 3. Common Android Penetration Testing Tools
  
  The following tools are commonly used during Android application security assessments.
  
  ### 3.1 ADB (Android Debug Bridge)
  
  ADB is a command-line tool that allows communication between a computer and an Android device or emulator.
  
  It is useful for:
  
  - Installing and running applications.
  - Accessing the Android shell.
  - Inspecting local storage.
  - Viewing application logs.
  - Transferring files between the computer and the device.
  
  ### 3.2 JADX
  
  JADX is a reverse engineering tool that converts DEX bytecode into Java-like pseudocode.
  
  It helps security testers:
  
  - Understand application logic.
  - Examine classes and methods.
  - Identify hardcoded secrets and API endpoints.
  - Analyze application configurations and resources.
  
  ### 3.3 APKTool
  
  APKTool is a tool for reverse engineering Android APK files.
  
  It allows testers to:
  
  - Decode APK resources.
  - Inspect the Android Manifest.
  - Analyze Smali code.
  - Modify application code and configuration files.
  - Rebuild an APK after making changes.
  
  The Smali code produced by APKTool represents Android bytecode in a human-readable assembly-like format.
  
  Modifying an application and rebuilding it is commonly known as **Application Patching**.
  
  ### 3.4 Ghidra
  
  Ghidra is an open-source reverse engineering framework developed by the National Security Agency (NSA).
  
  In Android security testing, it is mainly used to analyze native libraries written in C or C++, especially `.so` files.
  
  It provides disassembly and decompilation features that help us understand compiled native code.
  
  ### 3.5 Burp Suite
  
  Burp Suite is a web security testing platform that can also be used to test Android applications.
  
  It helps testers:
  
  - Intercept HTTP/HTTPS traffic.
  - Inspect requests and responses.
  - Modify network requests.
  - Analyze API communication.
  - Test authentication and authorization mechanisms.
  
  ### 3.6 Frida
  
  Frida is a dynamic instrumentation toolkit used to inspect and manipulate running applications.
  
  It allows security testers to inject JavaScript or native code into application processes.
  
  Common uses include:
  
  - Hooking Java and native methods.
  - Inspecting runtime values.
  - Modifying method behavior.
  - Analyzing application logic during execution.
  
  ### 3.7 Autopsy
  
  Autopsy is an open-source digital forensics platform.
  
  It can be used to analyze disk images and investigate digital evidence, including:
  
  - Files and directories.
  - Databases.
  - Logs.
  - Messages and call records, when available in the forensic data.
  
  ---
  
  ## 4. Automated Android Penetration Testing Tools
  
  Automated tools help identify common security issues more quickly.
  
  However, automated scanning does not replace manual analysis. Combining both approaches usually provides better results.
  
  ### 4.1 MobSF
  
  **Mobile Security Framework (MobSF)** is an automated security testing framework for Android, iOS, and Windows applications.
  
  It supports:
  
  - Static Analysis.
  - Dynamic Analysis.
  - Malware Analysis.
  
  It helps identify common security issues and provides useful analysis reports.
  
  ### 4.2 Drozer
  
  Drozer is an Android security assessment framework.
  
  It helps testers examine application components and simulate different attack scenarios.
  
  It is particularly useful for testing Android application attack surfaces, such as Activities, Services, Broadcast Receivers, and Content Providers.
  
  ### 4.3 QARK
  
  **Quick Android Review Kit (QARK)** is a static code analysis tool designed to identify potential security vulnerabilities in Android applications.
  
  It can also generate Proof-of-Concept APKs and ADB commands for some of the issues it discovers.
  
  ### 4.4 Objection
  
  Objection is a runtime mobile exploration toolkit built on top of Frida.
  
  It provides a convenient way to perform common runtime testing tasks without writing custom Frida scripts for every operation.
  
  One example is assisting with SSL Pinning bypass during authorized security testing.
  
  ### 4.5 Medusa
  
  Medusa is a modular framework based on Frida that automates several Android dynamic analysis techniques.
  
  Its features include:
  
  - Application enumeration.
  - Testing common application entry points.
  - Java and native method hooking.
  - Application patching.
  - Man-in-the-Middle (MITM) testing.
  
  It provides multiple modules that can be combined during an assessment.
  
  ### 4.6 AndroBugs
  
  AndroBugs is an Android vulnerability analysis framework that automatically scans applications for potential security issues.
  
  ---
  
  ## 5. Manual vs. Automated Testing
  
  Both manual and automated testing are important in Android application security assessments.
  
  | Manual Testing | Automated Testing |
  |---|---|
  | Requires the tester to investigate the application. | Uses tools to scan for common security issues. |
  | Helps understand application behavior and business logic. | Helps identify potential issues quickly. |
  | Provides deeper analysis when performed correctly. | May produce false positives or miss complex vulnerabilities. |
  | Examples: JADX, Burp Suite, Frida. | Examples: MobSF, QARK, AndroBugs. |
  
  **Important:** Automated tools are useful for discovering potential vulnerabilities, but every finding should be manually reviewed and validated.
  
  ---






  </details>



  





  
</details>






---



<details>
  <summary>Skills Assessment</summary>



# Android Fundamentals – Module Assessment

This section contains the practical questions from the Android Fundamentals module, along with the commands, steps, and results used to solve them.

---

## Question 1 – Finding the Application's Home Directory

**Task:** Install `myapp.apk` and identify its application data directory.

### 1. Install the APK

```bash
adb install "C:\Users\Dell\Downloads\myapp.apk"
```


<img width="1040" height="203" alt="image" src="https://github.com/user-attachments/assets/16eaf039-60cd-47f0-be45-be4a21b140aa" />

### 2. List Third-Party Applications

```bash
adb shell pm list packages -3
```

This command lists third-party applications installed on the emulator.

<img width="938" height="187" alt="image" src="https://github.com/user-attachments/assets/c9f5999f-c7e4-473d-8b4c-85d9522b3eb3" />


Find the package name of the target application:

```text
com.hackthebox.myapp
```

### 3. Identify the Application's Data Directory

```bash
adb shell dumpsys package com.hackthebox.myapp | findstr dataDir
```

The output shows the application's data directory.

**Hint:** The expected answer format is `/data/data/********`.


<img width="993" height="135" alt="image" src="https://github.com/user-attachments/assets/ae3b3984-0846-48af-b5f3-31d3fe9bacc5" />

**Answer:**

```text
/data/data/com.hackthebox.myapp
```

---

## Question 2 – Finding an Application's UID

**Task:** Find the UID of the `com.android.settings` application by inspecting its directory permissions.

### 1. Use a Rooted Emulator

The lab requires access to the application's protected directory. Use an emulator that supports ADB root.

```bash
adb root
```

### 2. Inspect the Application Directory

```bash
adb shell ls -l /data/user_de/0/com.android.settings
```

The output should contain directory ownership information similar to:

```text
drwx------  5 1000 1000 ... com.android.settings
```

The numeric owner ID represents the directory owner's UID.

**Note:** `1000` above is only an example, not the confirmed answer.



---

## Question 3 – Reading the Android Device Model

**Task:** Develop an Android application that displays the value returned by `Build.MODEL`.

### 1. Create the Application

Create a Native Android application using Java.

### 2. Update `MainActivity.java`

```java
package com.example.htb_module;

import android.os.Bundle;
import android.os.Build;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        TextView textView = new TextView(this);

        textView.setText(Build.MODEL);

        setContentView(textView);
    }
}
```





### 3. Run the Application

Deploy the application to the emulator and launch it.

`Build.MODEL` returns the model identifier of the Android device running the application.

**Answer:**

```text
sdk_gphone64_x86_64
```

<img width="971" height="402" alt="image" src="https://github.com/user-attachments/assets/452bd95a-46ca-48f6-abf6-5322c55f89cf" />



---

## Question 4 – Signing and Installing an APK

**Task:** Sign `myapp.apk`, install it, and launch the application to retrieve the message displayed on the screen.

### 1. Generate a Keystore (If Needed)

A keystore can be generated using `keytool`:

```bash
keytool -genkey -v -keystore research.keystore \
-alias research_key -keyalg RSA -keysize 2048 -validity 10000
```

This creates a keystore containing the key used to sign the APK.

**Note:** In this lab, I used the existing `key.keystore` file located in the parent directory.

### 2. Sign the APK

From the directory containing `myapp.apk`, run:

```bash
apksigner sign --ks ../key.keystore \
--out myapp-signed.apk myapp.apk
```

- `--ks`: Specifies the keystore file.
- `--out`: Specifies the output signed APK.
- `myapp.apk`: The original APK.

### 3. Verify the Signature

```bash
apksigner verify --verbose myapp-signed.apk
```

<img width="1133" height="237" alt="image" src="https://github.com/user-attachments/assets/3fa3d16e-2ed2-4a55-920c-9da1b18acd33" />


The verification output confirmed that the APK was successfully signed using the V1, V2, and V3 signature schemes.




### 4. Uninstall the Previous Version

Before installing the signed APK, remove any previously installed version:

```bash
adb uninstall com.hackthebox.myapp
```

### 5. Install the Signed APK

```bash
adb install myapp-signed.apk
```

### 6. Launch the Application

Open the application from the emulator's app launcher.

Read the message displayed on the screen.

**Answer:**


<img width="722" height="768" alt="image" src="https://github.com/user-attachments/assets/71b2d1f8-7198-488a-9b05-2ce4085316e8" />



---

  
</details>

















---
---
---
---

| Abbreviation | Full Name                          | Meaning and Function                                                             |
| ------------ | ---------------------------------- | -------------------------------------------------------------------------------- |
| SDK          | Software Development Kit           | A collection of tools required to develop Android applications.                  |
| NDK          | Native Development Kit             | A set of tools used to develop parts of an application using C and C++.          |
| JNI          | Java Native Interface              | A mechanism that allows Java or Kotlin code to interact with C/C++ code.         |
| JDK          | Java Development Kit               | A set of tools used for Java development and programming.                        |
| JRE          | Java Runtime Environment           | An environment used to run Java applications.                                    |
| JVM          | Java Virtual Machine               | A virtual machine that executes Java bytecode.                                   |
| AVD          | Android Virtual Device             | A virtual Android device used for testing applications.                          |
| ADB          | Android Debug Bridge               | A tool used to communicate with an Android device from a computer.               |
| APK          | Android Package Kit                | An installation package format for Android applications.                         |
| AAB          | Android App Bundle                 | A publishing format used to distribute Android applications through Google Play. |
| ART          | Android Runtime                    | The runtime environment responsible for executing Android applications.          |
| DEX          | Dalvik Executable                  | A file format that contains executable code for Android applications.            |
| AAPT         | Android Asset Packaging Tool       | A tool used to process and package Android application resources.                |







