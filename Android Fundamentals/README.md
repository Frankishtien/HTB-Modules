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

## Second topic(Android Operating System)

----
----
----
----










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
    <summary></summary>
  </details>



- <details>
    <summary></summary>
  </details>




  
</details>




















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
| IDE          | Integrated Development Environment | A software development environment, such as Android Studio.                      |
| APK          | Android Package Kit                | An installation package format for Android applications.                         |
| AAB          | Android App Bundle                 | A publishing format used to distribute Android applications through Google Play. |
| ART          | Android Runtime                    | The runtime environment responsible for executing Android applications.          |
| DEX          | Dalvik Executable                  | A file format that contains executable code for Android applications.            |
| AAPT         | Android Asset Packaging Tool       | A tool used to process and package Android application resources.                |







