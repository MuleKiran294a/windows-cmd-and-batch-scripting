# Windows Batch Scripting

## 1. Overview

Batch scripting is a way to automate tasks in Windows using a text file containing multiple CMD commands.

A batch file has the `.bat` extension. When we execute it, Windows runs the commands written inside the file automatically, one after another.

In this section, I have practised basic Windows batch scripting concepts and commands.

## 2. Basic Batch Scripting Commands

### 1. `@echo off` – Hide Command Display

**Use:** Prevents commands from being displayed while the batch file is running. It makes the output cleaner.

**Example:**
```bat
@echo off
```

### 2. `echo` – Display a Message

**Use:** Displays text or messages on the Command Prompt screen.

**Example:**
```bat
@echo off
echo Welcome to Batch Scripting
```

### 3. `pause` – Pause Execution

**Use:** Stops the batch file temporarily and waits for the user to press a key.

**Example:**
```bat
@echo off
echo Batch file is running
pause
```
**Practical Screenshot:**

![Hello Batch File](hello-batch-file.png)

### 4. `cls` – Clear the Screen

**Use:** Clears the Command Prompt screen.

**Example:**
```bat
@echo off
cls
echo Screen cleared successfully
pause
```

### 5. `set` – Create a Variable

**Use:** Creates a variable to store information that can be used later in the batch file.

**Example:**
```bat
@echo off
set name=Kiran
echo Hello %name%
pause
```
**Practical Screenshot:**

![Batch variables](batch-variables.png)

### 6. `if` – Check a Condition

**Use:** Checks whether a condition is true or false and performs an action accordingly.

**Example:**
```bat
@echo off
set /p choice=Enter yes or no:
if /i "%choice%"=="yes" echo You selected Yes
if /i "%choice%"=="no" echo You selected No
pause
```
**Practical Screenshot:**

![Batch condition](batch-condition.png)

### 7. `for` – Repeat Commands

**Use:** Repeats a command for multiple values.

**Example:**
```bat
@echo off
for %%i in (1 2 3 4 5) do echo Number %%i
pause
```
**Practical Screenshot:**

![Batch loop](batch-loop.png)

### 8. `mkdir` – Create a Folder

**Use:** Creates a new folder using a batch file.

**Example:**
```bat
@echo off
mkdir PracticeFolder
echo Folder created successfully
pause
```
**Practical Screenshot:**

![Folder Automation](folder-automation.png)

## 3. Practical Implementation

The following activities help understand basic batch scripting:

- Creating and executing a batch file.
- Displaying messages using the echo command.
- Pausing batch file execution.
- Creating and using variables.
- Checking conditions using the if command.
- Repeating commands using the for command.
- Automating folder creation.

## 4. Learning Outcomes

After practising these commands, I learned how to:

- Understand the basics of Windows batch scripting.
- Create and execute `.bat` files.
- Display messages using batch commands.
- Store and use variables.
- Apply basic conditional statements.
- Repeat commands using loops.
- Automate simple Windows tasks.

## 5. Tools Used

- Windows Command Prompt (CMD)
- Notepad
- Windows Operating System

---

**This section is part of my Windows CMD and Batch Scripting practice repository.**
