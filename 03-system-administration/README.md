# Windows System Administration Commands

## 1. Overview

System administration commands in Windows CMD help users check computer information, monitor running processes, and manage basic system operations.

In this section, I have practised some useful Windows CMD commands related to system administration.

## 2. Commands and Their Uses

### 1. `systeminfo` – Display System Information

**Use:** Displays detailed information about the computer, such as the operating system, system model, processor, memory, and Windows version.

**Command:**
```cmd
systeminfo
```
**Practical Screenshot:**

![System Info](system-info.png)


### 2. `hostname` – Display Computer Name

**Use:** Displays the name assigned to the computer on the network.

**Command:**
```cmd
hostname
```
**Practical Screenshot:**

![Hostname](hostname.png)

### 3. `tasklist` – Display Running Processes

**Use:** Shows the programs and processes currently running on the computer.

**Command:**
```cmd
tasklist
```
**Practical Screenshot:**

![Running Processes](running-processes.png)

### 4. `taskkill` – Terminate a Running Process

**Use:** Used to stop a running program or process from the command prompt.

**Command:**
```cmd
taskkill /IM notepad.exe /F
```
**Practical Screenshot:**

![Task Management](task-management.png)

**Note:** This example forcefully closes Notepad. Open Notepad first and save any important work before practising this command.

### 5. `shutdown` – Shut Down or Restart the Computer

**Use:** Used to shut down or restart a Windows computer through CMD.

**Commands:**

Shut down the computer:
```cmd
shutdown /s
```

Restart the computer:
```cmd
shutdown /r
```

Cancel a scheduled shutdown:
```cmd
shutdown /a
```

**Note:** These commands can affect your computer immediately or schedule a shutdown. Understand the command before executing it. Save your work first.

## 3. Practical Implementation

The above commands are useful for understanding basic Windows system administration.

Practical activities include:

- Checking detailed system information.
- Identifying the computer name.
- Viewing currently running processes.
- Understanding how to terminate a running application.
- Learning shutdown and restart commands.

## 4. Learning Outcomes

After practising these commands, I learned how to:

- View important computer and operating system details.
- Identify the computer name.
- Monitor running applications and processes.
- Understand basic process management.
- Learn Windows shutdown and restart operations using CMD.

## 5. Tools Used

- Windows Command Prompt (CMD)
- Windows Operating System

---

**This section is part of my Windows CMD and Batch Scripting practice repository.**
