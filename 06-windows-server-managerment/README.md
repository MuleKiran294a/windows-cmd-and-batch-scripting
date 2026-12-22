# Windows Service Management

## 1. Introduction

Windows Services are programs that run in the background of a computer and perform different tasks without requiring users to open them manually.

This practical demonstrates how to view and understand Windows services using Command Prompt.

## 2. Objective

To learn and practise Windows Service Management commands and understand the information displayed about Windows services.

## 3. Practical Environment

- **Platform:** VMware Workstation Pro
- **Operating System:** Windows
- **Tool:** Windows Command Prompt
- **Practical Type:** Hands-on practice

## 4. Commands Practised

### 1. Display All Windows Services

**Command:**
```cmd
sc query
```

**Purpose:** Displays information about Windows services available on the computer.

**What I learned:** How to view service names, display names and their current states.

**Screenshot:**

![Display All Windows Services](screenshots/service-query.png)

### 2. Display a Specific Windows Service

**Command:**
```cmd
sc query Appinfo
```

**Purpose:** Displays information about the Application Information service.

**What I learned:** How to check the current status of a specific Windows service.

**Screenshot:**

![Specific Service Information](screenshots/service-query-appinfo.png)

### 3. Check Windows Service Configuration

**Command:**
```cmd
sc qc Appinfo
```

**Purpose:** Displays the configuration details of the Application Information service.

**What I learned:** How to view service configuration, startup type, executable path and dependencies.

**Screenshot:**

![Service Configuration](screenshots/service-configuration-appinfo.png)

### 4. Display Extended Service Information

**Command:**
```cmd
sc queryex Appinfo
```

**Purpose:** Displays extended information about the Application Information service, including its Process ID (PID).

**What I learned:** How to view additional service details and identify its associated process ID.

**Screenshot:**

![Extended Service Information](screenshots/service-query-extended.png)

## 5. Learning Outcomes

Through this practical, I learned:

- Basic concepts of Windows Services.
- How to view all available Windows services.
- How to check the status of a specific service.
- How to view Windows service configuration details.
- How to identify the Process ID associated with a service.

## 6. Conclusion

This practical helped me understand Windows Service Management and gain hands-on experience using Command Prompt commands to view and examine Windows services.
