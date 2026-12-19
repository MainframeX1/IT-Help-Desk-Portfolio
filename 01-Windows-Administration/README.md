
# Project 01 — Windows Administration & Diagnostics

## Project Overview

This hands-on lab focuses on fundamental Windows administration and system diagnostics used by Tier 1 IT Support and Help Desk technicians.

## Objective

Collect, analyze, and document workstation information to support hardware identification, operating system compatibility, and technical troubleshooting.

## Lab Environment

- Windows 11 Home
- Physical workstation
- Windows Command Prompt
- AMD processor
- 16 GB RAM

## Task 1 — Workstation Identification

Command: `hostname`

Successfully identified the workstation hostname.

This command helps IT technicians identify devices when investigating technical issues and documenting support tickets.

## Task 2 — User Identification

Command: `whoami`

Successfully identified the current user account and confirmed the local computer account context.

This command is useful when investigating authentication, account permissions, and user access issues.

## Task 3 — System Diagnostics

Command: `systeminfo`

Successfully retrieved and analyzed the workstation configuration.

| Component | Result |
|---|---|
| Operating System | Windows 11 Home |
| OS Build | 26300 |
| Manufacturer | MSI |
| System Model | MS-7C95 |
| Architecture | x64 |
| Processor | AMD, approximately 3.6 GHz |
| Physical Memory | Approximately 16 GB |
| Available Memory | 6,681 MB |
| Domain Membership | WORKGROUP |
| Network Connection | Ethernet |
| DHCP | Enabled |
| Virtualization-Based Security | Running |

## Skills Demonstrated

- Windows system diagnostics
- Command-line administration
- Workstation identification
- User account identification
- Hardware and software identification
- Workgroup and domain awareness
- Technical documentation

## Workplace Application

These diagnostic techniques can assist IT support technicians with workstation inventory, performance investigations, software compatibility checks, and initial help desk troubleshooting.

## Outcome

Successfully collected and interpreted workstation information without modifying system settings.

## Project Status

In Progress

Additional exercises will cover process management, Windows services, user account administration, and event logs.


## Supporting Evidence

Personal information has been redacted for privacy.

### Workstation and User Identification


![Hostname and Whoami Results](screenshots/hostname-whoami%20%281%29.png)


### Windows System Diagnostics

![System Information Results](screenshots/systeminfo.png)


## Process Management & Troubleshooting

### Objective

Identify, monitor, and manage running Windows processes using Command Prompt and Task Manager to develop practical IT support and troubleshooting skills.

### Tools Used

- Windows Command Prompt
- Windows Task Manager
- Tasklist
- Taskkill

### Process Identification

Command:

`tasklist`

Successfully identified running applications, background processes, system processes, process IDs (PIDs), and memory utilization.

![Running Processes](screenshots/tasklist.png)

### CPU Utilization Analysis

Used Windows Task Manager to sort running processes by CPU utilization and identify applications consuming processing resources.

Observed overall CPU utilization of 7%.

![CPU Utilization](screenshots/task-manager-cpu.png)

### Memory Utilization Analysis

Sorted running processes by memory utilization to identify applications consuming system memory.

Observed overall memory utilization of 47%. Microsoft Edge was the highest listed memory-consuming application at the time of this observation.

![Memory Utilization](screenshots/task-manager-memory.png)

### Process Filtering

Used the following commands to isolate specific running applications:

`tasklist /FI "IMAGENAME eq msedge.exe"`

`tasklist /FI "IMAGENAME eq steam.exe"`

Successfully identified application-specific processes, process IDs, and memory usage.

![Process Filtering](screenshots/tasklist-filter.png)

### Process Termination and Troubleshooting

Launched Notepad as a controlled test application.

Identified two Notepad processes using:

`tasklist /FI "IMAGENAME eq notepad.exe"`

Attempted to terminate a specific process using:

`taskkill /PID 24132`

The initial termination attempt failed because the process required forced termination.

Applied the following corrective action:

`taskkill /F /PID 24132`

Successfully terminated the targeted process.

Verified the result by running:

`tasklist /FI "IMAGENAME eq notepad.exe"`

Confirmed that the targeted process was no longer running while the other Notepad process remained active.

![Process Termination and Verification](screenshots/taskkill-verification.png)

### Lessons Learned

- Identify running applications and system processes.
- Analyze CPU and memory utilization.
- Filter processes using executable names.
- Identify individual processes using PIDs.
- Interpret command-line error messages.
- Perform targeted process termination.
- Verify corrective actions after troubleshooting.
- Understand the importance of saving user data before forcibly terminating applications.
- Avoid terminating critical Windows system processes.

### Exercise Status

Completed successfully.


---

## Windows Service Management & Troubleshooting

### Objective

Develop practical experience identifying, inspecting, managing, and troubleshooting Windows services using the Services Management Console and Command Prompt.

### Tools Used

- Windows Services Management Console
- Command Prompt (Administrator)
- Windows Service Control (SC)
- Windows 11

### Service Identification

Opened the Windows Services Management Console using:

```cmd
services.msc
```

Reviewed installed services, operational statuses, startup types, and service descriptions.

![Windows Services Overview](screenshots/windows-services.png)

### Print Spooler Inspection

Identified and inspected the Print Spooler service, which manages print jobs and communication with printers.

Service configuration:

- Display Name: Print Spooler
- Service Name: Spooler
- Startup Type: Automatic
- Initial Status: Running
- Executable: spoolsv.exe

![Print Spooler Properties](screenshots/print-spooler-properties.png)

### Baseline Diagnostic Testing

Verified the initial operational status using:

```cmd
sc query spooler
```

Confirmed that the service was running before introducing a simulated failure.

![Print Spooler Query](screenshots/print-spooler-query.png)

### Simulated Help Desk Scenario

A user reports being unable to print documents from a Windows workstation.

To simulate a service-related printing issue, the Print Spooler service was intentionally stopped.

```cmd
sc stop spooler
```

A repeated stop command returned Windows error 1062, indicating that the service was no longer running.

The service status was verified using:

```cmd
sc query spooler
```

Result: STATE 1 — STOPPED

### Resolution

Restored the Print Spooler service using:

```cmd
sc start spooler
```

The service initially reported START_PENDING.

Performed a follow-up diagnostic query:

```cmd
sc query spooler
```

Final results:

- Service Status: RUNNING
- Windows Exit Code: 0
- Service Exit Code: 0
- Service successfully restored

![Print Spooler Troubleshooting](screenshots/print-spooler-troubleshooting.png)

### Lessons Learned

- Identify Windows services and their operational purposes.
- Differentiate between service names and display names.
- Understand service startup types and operational states.
- Use administrative privileges to manage Windows services.
- Interpret Windows service error codes.
- Diagnose and restore stopped services.
- Verify service recovery before closing a support ticket.
- Document troubleshooting procedures and supporting evidence.

### Lab Outcome

Successfully simulated, diagnosed, and resolved a Windows service interruption. Service recovery was verified through command-line diagnostics.

Physical printer functionality was not tested during this lab.





