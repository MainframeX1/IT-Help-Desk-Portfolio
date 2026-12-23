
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


---

## Event Viewer & Log Analysis

### Objective

Develop practical experience investigating Windows system and application errors, identifying service failures, correlating event logs with command-line diagnostics, and assessing end-user impact.

### Tools Used

- Windows Event Viewer
- Windows Services Management Console
- Command Prompt (Administrator)
- Windows Service Control (SC)

### Incident Description

During a routine review of Windows System logs, recurring Epic Online Services termination errors were identified.

### Initial Event Log Analysis

Identified the following event information:

- Log Name: System
- Source: Service Control Manager
- Event ID: 7024
- Service: Epic Online Services
- Service-Specific Error Code: 75

### Service Identification

Identified the internal service name using:

```cmd
sc getkeyname "Epic Online Services"
```

Result: EpicOnlineServices

### Service Status and Configuration

Inspected the service status using:

```cmd
sc query EpicOnlineServices
```

Initial results:

- Service Status: STOPPED
- Windows Exit Code: 1066
- Service Exit Code: 75

Inspected the service configuration using:

```cmd
sc qc EpicOnlineServices
```

Configuration findings:

- Startup Type: DEMAND_START (Manual)
- Service Account: LocalSystem

### Service Startup Testing

Attempted to manually start the service using an elevated Command Prompt:

```cmd
sc start EpicOnlineServices
```

The service initially reported START_PENDING.

Performed a follow-up status check:

```cmd
sc query EpicOnlineServices
```

Results:

- Service Status: STOPPED
- Windows Exit Code: 1066
- Service Exit Code: 77

### Event Correlation

Returned to Windows Event Viewer and identified a newly generated Event ID 7024 containing service-specific error code 77.

This confirmed that the manual service startup attempt generated a corresponding System event log entry.

### Application Log Investigation

Filtered Windows Application logs to investigate potentially related errors.

Identified a separate application crash:

- Event ID: 1000
- Source: Application Error
- Faulting Application: EACefSubProcess.exe
- Faulting Module: KERNELBASE.dll
- Exception Code: 0xe0000008

No connection between the EA application crash and Epic Online Services was established.

Searched the filtered Application logs for Epic-related entries. No matching results were found.

### Investigation Findings

- Recurring Epic Online Services termination errors were identified.
- Service-specific error codes 75 and 77 were recorded.
- The service was configured for manual startup.
- Manual service startup did not maintain a running state.
- Command-line diagnostic results were correlated with System event logs.
- No Epic-related entries were found within the filtered Application logs.
- The underlying cause of the service termination remains unconfirmed.

### Functional Testing

Performed application functionality testing to determine end-user impact.

| Test | Result |
|---|---|
| Epic Games Launcher startup | Passed |
| Fortnite startup | Passed |
| Account authentication | Passed |
| Online matchmaking | Passed |
| Connection and service error checks | Passed |

### Incident Assessment

- Incident ID: INC-001
- Priority: Low
- User Impact: None observed during testing
- Root Cause: Unconfirmed
- Incident Status: Monitoring recommended

### Resolution and Recommendations

No user-facing functionality issues were observed during testing.

No additional corrective action was performed because the application remained functional.

Continued monitoring is recommended. Further investigation or escalation would be appropriate if service errors begin affecting application functionality.

### Lessons Learned

- Navigate and filter Windows event logs.
- Identify event IDs and error sources.
- Inspect Windows service configurations.
- Interpret service-specific exit codes.
- Correlate command-line diagnostics with event logs.
- Distinguish potentially unrelated application errors.
- Assess end-user impact before implementing corrective actions.
- Avoid unnecessary system modifications.
- Document incident findings and escalation recommendations.

### Lab Outcome

Successfully investigated a Windows service termination incident using Event Viewer and command-line diagnostic tools.

Completed functional testing and determined that no immediate corrective action was necessary based on the observed user experience.

The underlying service error remains unresolved and is recommended for monitoring.

---

## Event Viewer & Log Analysis

### Objective

Develop practical experience investigating Windows system and application errors, identifying service failures, correlating event logs with command-line diagnostics, and assessing end-user impact.

### Tools Used

- Windows Event Viewer
- Windows Services Management Console
- Command Prompt (Administrator)
- Windows Service Control (SC)

### Incident Description

During a routine review of Windows System logs, recurring Epic Online Services termination errors were identified.

### Initial Event Log Analysis

Identified the following event information:

- Log Name: System
- Source: Service Control Manager
- Event ID: 7024
- Service: Epic Online Services
- Service-Specific Error Code: 75

### Service Identification

Identified the internal service name using:

```cmd
sc getkeyname "Epic Online Services"
```

Result: EpicOnlineServices

### Service Status and Configuration

Inspected the service status using:

```cmd
sc query EpicOnlineServices
```

Initial results:

- Service Status: STOPPED
- Windows Exit Code: 1066
- Service Exit Code: 75

Inspected the service configuration using:

```cmd
sc qc EpicOnlineServices
```

Configuration findings:

- Startup Type: DEMAND_START (Manual)
- Service Account: LocalSystem

### Service Startup Testing

Attempted to manually start the service using an elevated Command Prompt:

```cmd
sc start EpicOnlineServices
```

The service initially reported START_PENDING.

Performed a follow-up status check:

```cmd
sc query EpicOnlineServices
```

Results:

- Service Status: STOPPED
- Windows Exit Code: 1066
- Service Exit Code: 77

### Event Correlation

Returned to Windows Event Viewer and identified a newly generated Event ID 7024 containing service-specific error code 77.

This confirmed that the manual service startup attempt generated a corresponding System event log entry.

### Application Log Investigation

Filtered Windows Application logs to investigate potentially related errors.

Identified a separate application crash:

- Event ID: 1000
- Source: Application Error
- Faulting Application: EACefSubProcess.exe
- Faulting Module: KERNELBASE.dll
- Exception Code: 0xe0000008

No connection between the EA application crash and Epic Online Services was established.

Searched the filtered Application logs for Epic-related entries. No matching results were found.

### Investigation Findings

- Recurring Epic Online Services termination errors were identified.
- Service-specific error codes 75 and 77 were recorded.
- The service was configured for manual startup.
- Manual service startup did not maintain a running state.
- Command-line diagnostic results were correlated with System event logs.
- No Epic-related entries were found within the filtered Application logs.
- The underlying cause of the service termination remains unconfirmed.

### Functional Testing

Performed application functionality testing to determine end-user impact.

| Test | Result |
|---|---|
| Epic Games Launcher startup | Passed |
| Fortnite startup | Passed |
| Account authentication | Passed |
| Online matchmaking | Passed |
| Connection and service error checks | Passed |

### Incident Assessment

- Incident ID: INC-001
- Priority: Low
- User Impact: None observed during testing
- Root Cause: Unconfirmed
- Incident Status: Monitoring recommended

### Resolution and Recommendations

No user-facing functionality issues were observed during testing.

No additional corrective action was performed because the application remained functional.

Continued monitoring is recommended. Further investigation or escalation would be appropriate if service errors begin affecting application functionality.

### Lessons Learned

- Navigate and filter Windows event logs.
- Identify event IDs and error sources.
- Inspect Windows service configurations.
- Interpret service-specific exit codes.
- Correlate command-line diagnostics with event logs.
- Distinguish potentially unrelated application errors.
- Assess end-user impact before implementing corrective actions.
- Avoid unnecessary system modifications.
- Document incident findings and escalation recommendations.

### Lab Outcome

Successfully investigated a Windows service termination incident using Event Viewer and command-line diagnostic tools.

Completed functional testing and determined that no immediate corrective action was necessary based on the observed user experience.

The underlying service error remains unresolved and is recommended for monitoring.


### Supporting Evidence

The following screenshots document the investigation, diagnostic commands, and event log findings.

#### 1. Initial System Log Investigation

![Windows System Logs](screenshots/event-viewer-system.png)

#### 2. Initial Service Termination Error

![Event ID 7024 - Error 75](screenshots/event-viewer-service-error-75.png)

#### 3. Service Identification and Status

![Epic Online Services Query](screenshots/epic-service-query.png)

#### 4. Service Configuration

![Epic Online Services Configuration](screenshots/epic-service-configuration.png)

#### 5. Manual Service Startup Testing

![Service Startup Test](screenshots/epic-service-start-test.png)

#### 6. Follow-up Service Termination Error

![Event ID 7024 - Error 77](screenshots/event-viewer-service-error-77.png)

#### 7. Application Log Investigation

![Application Error - Event ID 1000](screenshots/event-viewer-application-error-1000.png)

#### 8. Application Log Search

![Epic Application Log Search](screenshots/event-viewer-epic-search-no-results.png)

### Privacy and Security

Personal usernames, computer hostnames, and unnecessary unique identifiers have been redacted from supporting screenshots to protect sensitive information while preserving technical evidence.











