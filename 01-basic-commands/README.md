# Basic Windows CMD Commands

## 1. Overview

Windows Command Prompt (CMD) is a command-line tool that allows users to interact with the Windows operating system by entering commands. It helps perform various tasks such as navigating directories, managing files and folders, and checking basic system information.

This section covers commonly used CMD commands that help beginners understand the command-line environment and perform basic operations.

## 2. Basic CMD Commands

### 2.1 `dir` – Display Files and Folders

**Purpose:** Displays a list of files and folders available in the current directory.

**Example:**
```cmd
dir
```

**Explanation:** When this command is executed, CMD displays the names of files and folders present in the current location.

**Practical Screenshot:**

![Directory Listing](directory-listing.png)

### 2.2 `cd` – Change Directory

**Purpose:** Used to navigate from one directory to another.

**Example:**
```cmd
cd Documents
```

**Explanation:** Moves the current location into the Documents folder, if that folder exists in the current directory.

**Practical Screenshot:**

![Directory Navigation](directory-navigation.png)

### 2.3 `cd..` – Move to the Parent Directory

**Purpose:** Moves one level back from the current directory.

**Example:**
```cmd
cd..
```

**Explanation:** If the current location is `C:\Users\HP\Documents`, executing this command takes you to `C:\Users\HP`.

**Practical Screenshot:**

![Directory Navigation](directory-navigation.png)

### 2.4 `D:` – Switch Drive

**Purpose:** Changes the current drive from one drive to another.

**Example:**
```cmd
D:
```

**Explanation:** Switches the command-line location to the D drive.

**Practical Screenshot:**

![Drive Navigation](drive-navigation.png)

### 2.5 `cls` – Clear the Screen

**Purpose:** Clears the existing text displayed in the Command Prompt window.

**Example:**
```cmd
cls
```

**Explanation:** Removes the previous command output from the screen and gives you a clean workspace.

### 2.6 `tree` – Display Folder Structure

**Purpose:** Displays the folder structure of a directory in a tree-like format.

**Example:**
```cmd
tree
```

**Explanation:** Shows folders and their subfolders in a structured format, making directory organization easier to understand.

### 2.7 `hostname` – Display Computer Name

**Purpose:** Displays the name assigned to the computer.

**Example:**
```cmd
hostname
```

**Explanation:** Shows the computer's hostname, which can be useful when identifying a system on a network.

**Practical Screenshot:**

![System Information](system-information.png)

### 2.8 `ver` – Display Windows Version

**Purpose:** Displays the Windows operating system version.

**Example:**
```cmd
ver
```

**Explanation:** Shows the Windows version information through Command Prompt.

**Practical Screenshot:**

![System Information](system-information.png)

## 3. Practical Implementation

The following commands can be executed one by one in Windows Command Prompt to practice basic navigation and system information tasks.

```cmd
dir
cd Documents
cd..
D:
cls
tree
hostname
ver
```

*Note: Some commands depend on your current directory and available folders. For example, `cd Documents` works only if a Documents folder exists in your current location.*

## 4. Learning Outcomes

After practicing these commands, I learned how to:

- View files and folders in a directory.
- Navigate between directories.
- Switch between different drives.
- Clear the Command Prompt screen.
- Understand folder structures.
- Check basic computer and Windows information.

## 5. Tools Used

- Windows Command Prompt (CMD)
- Windows Operating System

---

*Learning through practical implementation, one command at a time.*
