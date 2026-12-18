# File and Folder Management Using Windows CMD

## 1. Overview

Windows Command Prompt provides several commands to manage files and folders without using the graphical File Explorer.

This section covers practical commands used to create, view, copy, move, rename and delete files and folders.

## 2. File and Folder Management Commands

### 2.1 `mkdir` – Create a Folder

**Purpose:** Creates a new directory (folder) at the specified location.

**Example:**
```cmd
mkdir CMD-Practice
```

**Explanation:** Creates a new folder named `CMD-Practice` in the current directory.

**Practical Screenshot:**

![Folder Creation](folder-creation.png)

### 2.2 `rmdir` – Remove a Folder

**Purpose:** Deletes an empty directory.

**Example:**
```cmd
rmdir CMD-Practice
```

**Explanation:** Removes the folder named `CMD-Practice` if it is empty.

**Practical Screenshot:**

![Folder Deletion](folder-deletion.png)

### 2.3 `copy` – Copy a File

**Purpose:** Copies a file from one location to another.

**Example:**
```cmd
copy file.txt D:\Backup
```

**Explanation:** Copies `file.txt` into the `D:\Backup` folder, provided the source file and destination folder exist.

**Practical Screenshot:**

![File Copying](file-copying.png)

### 2.4 `move` – Move a File

**Purpose:** Moves a file from one location to another.

**Example:**
```cmd
move file.txt D:\Backup
```

**Explanation:** Moves `file.txt` into the `D:\Backup` folder. The file is removed from its original location after a successful move.

**Practical Screenshot:**

![File Moving](file-moving.png)

### 2.5 `ren` – Rename a File

**Purpose:** Changes the name of an existing file.

**Example:**
```cmd
ren oldfile.txt newfile.txt
```

**Explanation:** Renames `oldfile.txt` to `newfile.txt` in the current directory.

**Practical Screenshot:**

![File Renaming](file-renaming.png)

### 2.6 `del` – Delete a File

**Purpose:** Deletes one or more files.

**Example:**
```cmd
del file.txt
```

**Explanation:** Deletes `file.txt` from the current directory. Use this command carefully because deleted files may not be recoverable easily.

**Practical Screenshot:**

![File Deletion](file-deletion.png)

### 2.7 `type` – Display File Contents

**Purpose:** Displays the text stored inside a file.

**Example:**
```cmd
type notes.txt
```

**Explanation:** Displays the contents of `notes.txt` directly in the Command Prompt window.

**Practical Screenshot:**

![File Viewing](file-viewing.png)

## 3. Learning Outcomes

After practicing these commands, I learned how to:

- Create and remove folders.
- Copy files between locations.
- Move files from one folder to another.
- Rename existing files.
- Delete files using CMD.
- View text file contents through Command Prompt.

## 4. Tools Used

- Windows Command Prompt (CMD)
- Windows Operating System

---

*Learning file management through practical CMD operations.*
