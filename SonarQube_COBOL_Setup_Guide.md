# 🎯 SonarQube + COBOL (Unisys) Complete Setup Guide

---

## 🧩 Project Overview

### One-line Agenda
Customize and extend SonarQube rules to analyze Unisys COBOL (COBOL-85 / COBOL-74) for code quality, security, and maintainability.

### Objectives
- Enable SonarQube for Unisys COBOL
- Customize rules (Unisys standards + legacy practices)
- Generate reports (bugs, code smells, vulnerabilities, technical debt)
- Integrate into CI/CD pipelines
- Avoid enterprise licensing (use Community Edition)
- Build Proof of Concept (POC)

### Deliverables
- Customized SonarQube rules
- COBOL scan reports
- Demo setup
- Source code

### 3-Line Summary
This project customizes SonarQube for Unisys COBOL systems. It enables automated code quality and security analysis. It integrates legacy COBOL into modern DevOps practices without expensive licenses.

---

## ⚙️ Complete Step-by-Step Setup

### Step 1: Install Java

Check Java version:

```bash
java -version
```

**Requirement:** Java 17 or higher

---

### Step 2: SonarQube Installation Path

```
D:\Kishore\Unisys SonarColab\sonarqube-26.1.0.118079
```

---

### Step 3: Fix Java Path ⚠️ VERY IMPORTANT

Navigate to:

```
D:\Kishore\Unisys SonarColab\sonarqube-26.1.0.118079\bin\windows-x86-64
```

Open the file:

```
StartSonar.bat
```

Add these lines at the **TOP** of the file:

```bat
set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-21.0.9.10-hotspot
set PATH=%JAVA_HOME%\bin;%PATH%
```

**Rules:**
- No quotes around paths
- Must be the first lines in the file
- No spaces before `set`

---

### Step 4: Start SonarQube

```bat
cd /d "D:\Kishore\Unisys SonarColab\sonarqube-26.1.0.118079\bin\windows-x86-64"
StartSonar.bat
```

Wait until the console shows:

```
SonarQube is operational
```

---

### Step 5: Open SonarQube Dashboard

Open in browser:

```
http://localhost:9000
```

**Login credentials:**

| Field    | Value   |
|----------|---------|
| Username | `admin` |
| Password | `admin` |

---

### Step 6: Generate Token

1. Go to **Profile → My Account → Security**
2. Click **Generate Token**

Example token name:

```
sonar-token
```

> 📝 Save the generated token — it won't be shown again.

---

### Step 7: Install SonarScanner

Example installation path:

```
D:\Kishore\sonar-scanner
```

Add to system **PATH**:

```
D:\Kishore\sonar-scanner\bin
```

Verify installation:

```bash
sonar-scanner -v
```

---

### Step 8: Create Project Folder

```
D:\Kishore\COBOL_Project\Unused1
```

**Project structure:**

```
Unused1/
│
├── program.cbl
└── sonar-project.properties
```

---

### Step 9: Add COBOL Program

Create `program.cbl` with the following content:

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. UNUSED1.

DATA DIVISION.
WORKING-STORAGE SECTION.
01 WS-NAME    PIC X(20).
01 WS-AGE     PIC 9(3).
01 WS-MESSAGE PIC X(50).

PROCEDURE DIVISION.
MAIN-PARA.
    MOVE "JOHN" TO WS-NAME.
    MOVE "HELLO, JOHN" TO WS-MESSAGE.
    DISPLAY WS-MESSAGE.
    STOP RUN.
```

> ⚠️ `WS-AGE` is declared but never used → This will be flagged as a **Code Smell**

---

### Step 10: Create sonar-project.properties

Create `sonar-project.properties` in the project root:

```properties
sonar.projectKey=Unused1
sonar.projectName=Unused1
sonar.projectVersion=1.0

sonar.sources=.
sonar.sourceEncoding=UTF-8

sonar.host.url=http://localhost:9000
sonar.login=YOUR_TOKEN
```

> 🔁 Replace `YOUR_TOKEN` with the token generated in Step 6.

---

### Step 11: Run SonarScanner

```bat
cd /d D:\Kishore\COBOL_Project\Unused1
sonar-scanner
```

**Expected output:**

```
ANALYSIS SUCCESSFUL
```

---

### Step 12: View SonarQube Report

Navigate to:

```
http://localhost:9000 → Projects → Unused1
```

You will see metrics including:

| Metric              | Example Finding         |
|---------------------|------------------------|
| Bugs                | 0                      |
| Code Smells         | Unused Variable: WS-AGE |
| Vulnerabilities     | 0                      |
| Security Hotspots   | 0                      |

---

## 🧠 Key Concepts

### SonarQube
A static code analysis tool that detects:
- Bugs
- Vulnerabilities
- Code smells
- Maintainability issues

### COBOL
**COBOL** = Common Business-Oriented Language

Used extensively in:
- Banks
- Insurance companies
- Government systems

### COBOL-85
- Structured version of COBOL
- Improved readability
- Better maintainability

---

### Important Terms

| Term            | Meaning                                  |
|-----------------|------------------------------------------|
| Bug             | Logical error in code                    |
| Code Smell      | Poor coding practice                     |
| Vulnerability   | Security flaw                            |
| Static Analysis | Code checked without execution           |
| CI/CD           | Continuous Integration & Deployment      |
| Legacy System   | Old but still active production system   |

---

## ⚖️ SonarQube vs Manual Code Review

| Feature     | SonarQube          | Manual Review        |
|-------------|--------------------|----------------------|
| Speed       | Fast               | Slow                 |
| Coverage    | Full codebase      | Limited              |
| Consistency | High               | Depends on reviewer  |
| Cost        | Low                | High                 |

> ✅ **Best Practice:** Use **both** SonarQube and manual review together for maximum coverage.

---

## 🎯 Final Summary

- **SonarQube** improves the quality, security, and maintainability of COBOL systems.
- **COBOL** remains critical for legacy enterprise applications worldwide.
- This project brings **modern DevOps practices** to legacy COBOL environments without requiring expensive enterprise licenses.

---

*Generated for Unisys COBOL + SonarQube POC Project*
