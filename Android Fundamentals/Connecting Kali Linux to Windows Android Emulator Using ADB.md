

# Connecting Kali Linux to a Windows Android Emulator Using ADB

##  Objective

Run an Android Emulator on Windows and control it from Kali Linux using ADB, allowing us to execute Android Pentesting commands directly from Kali instead of working from Windows.

## 1. Verify That the Emulator Is Running on Windows

Open CMD on Windows and execute:



```bash
adb devices
```

Expected output:



```text
List of devices attached
emulator-5554   device
```

To verify the AVD name:



```bash
adb emu avd name
```

## 2. First Issue: Port 5037 Is Already in Use

Initially, we tried to start an ADB Server that could accept connections from other devices:



```bash
adb -a nodaemon server
```

However, the following error appeared:



```text
could not install *smartsocket* listener:
cannot bind to 0.0.0.0:5037
```

### Reason

Port `5037` was already being used by the original ADB Server, which was listening on:



```text
127.0.0.1:5037
```

This means that it only accepts local connections.

### How Did We Identify the Process Using the Port?



```cmd
netstat -ano | findstr LISTENING | findstr :5037
```

A PID appeared in the output. We then used:



```cmd
tasklist /FI "PID eq 16520"
```

We identified the process as:



```text
adb.exe
```

We tried to stop the server using:



```bash
adb kill-server
```

However, ADB restarted automatically, so Port 5037 remained occupied.

## 3. Solution: Run the ADB Server on a Different Port

Instead of using Port 5037, we decided to use Port 5038.

On Windows CMD:



```bash
adb -P 5038 -a nodaemon server
```

The command executed successfully without displaying any errors, and the CMD window remained open.

### Verify That the Server Is Running

We opened a new CMD window and executed:



```cmd
netstat -ano | findstr :5038
```

The following output appeared:



```text
0.0.0.0:5038 LISTENING
```

This means that the server is now listening on all network interfaces and can accept network connections, subject to firewall and network access rules.

## 4. Find the Windows IP Address

On Windows, we executed:



```cmd
ipconfig
```

We used the IPv4 address assigned to the Wi-Fi adapter:



```text
192.168.1.204
```

**Important:** This is a local network IP address. It may change if we connect to a different network or if the router assigns a new IP address.

## 5. Verify Connectivity Between Kali and Windows

From Kali Linux, we executed:



```bash
ping -c 4 192.168.1.204
```

Receiving Ping replies means that Kali can communicate with Windows over the network.

## 6. Connect Kali to the ADB Server

From Kali Linux, we executed:



```bash
adb -H 192.168.1.204 -P 5038 devices
```

The following output appeared:



```text
List of devices attached
emulator-5554   device
```

**Connection successful!**

Kali Linux can now detect the Android Emulator running on Windows.

## 7. Access the Android Shell

From Kali, we executed:



```bash
adb -H 192.168.1.204 -P 5038 shell
```

We can now execute Android commands directly from Kali Linux.

---

## Issues We Encountered and Their Solutions

|Issue|Cause|Solution|
|---|---|---|
|Port 5037 is already in use|The original ADB Server is using the port|We used Port 5038 instead|
|`adb kill-server` does not solve the problem|ADB automatically restarts|We started the server on a different port|


## 8. Final Connection Architecture



```text
Kali Linux
    |
    | ADB Client
    |
    | 192.168.1.204:5038
    |
Windows
    |
    | ADB Server (Port 5038)
    |
Android Emulator
    |
emulator-5554
```

**Important Notes:**

- Windows has the original ADB Server running on Port 5037.
- Windows has an additional ADB Server running on Port 5038.
- Kali Linux acts as an ADB Client and connects to the ADB Server running on Windows.
- The Android Emulator itself runs on Windows, not on Kali Linux.

## 9. Important Commands We Will Need Later

**List connected devices:**



```bash
adb -H 192.168.1.204 -P 5038 devices
```

**Access the Android Shell:**



```bash
adb -H 192.168.1.204 -P 5038 shell
```

**Check the Android version:**



```bash
adb -H 192.168.1.204 -P 5038 shell getprop ro.build.version.release
```

**List installed applications:**



```bash
adb -H 192.168.1.204 -P 5038 shell pm list packages
```

**Display device properties:**



```bash
adb -H 192.168.1.204 -P 5038 shell getprop
```

**Security Note:**

Running ADB on `0.0.0.0` makes it accessible through network interfaces. Access must be restricted using Windows Firewall to allow connections only from Kali's IP address on a trusted network.

Never expose the ADB Server to the internet or an untrusted public network.

---











