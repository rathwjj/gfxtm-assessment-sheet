---
title: "gfxtm Methodology & Assessment Terms"
date: 2026-03-17
draft: false
hidemeta: true
comments: false
description: "Technical definitions and audit logic for gfxtm Assessments."
# This hides it from search engines and internal site searches
robotsNoIndex: true
# This ensures it does not appear in "Regular Pages" lists or breadcrumbs if configured
hidden: true
---

_This page serves as **gfxtm**'s framework. It defines the technical terms used in our  <a href="https://docs.google.com/spreadsheets/d/1EVeZw4j1RUci8-cegDe4VYa0pZ6f8T4Tv6rlFv1AM9M/" target="_blank"><b>gfxtm’s Assessment Spreadsheet</b></a>, our testing logic, and the transparency of our results._

 And [**gfxtm's Assessment Guide**](/assessment-guide/) explains how to enter data, how the sheets are structured, and how results are interpreted.

![Assessment](/svg/flowchart.svg)

---

## I. Infrastructure Inventory **_(User Input)_**

The "Hardware Baseline" is the foundation of the audit. Accurate data here ensures the security scope is correctly defined.

### **Machine Name & ID**
* **Definition:** The unique network hostname or internal system identification.
* **Requirement:** Please identify the **Brand/Model** _(e.g., Dell PowerEdge, Raspberry Pi)_ or core specs _(CPU/RAM/Storage)_ for custom builds.

### **Network Profile**
* **Definition:** The logical configuration of the asset's connection.
* **Scope:** Includes IP assignment _(Static/DHCP)_, DNS, Gateway, Subnet, and interface type _(Fiber/Ethernet/Wi-Fi)_.

### **Protocols & Hardware Identifiers**
* **Standard IT:** Uses **MAC Address** for Ethernet/Wi-Fi.
* **Home Automation (HA):** Uses **EUI-64** _(Zigbee)_, **UUID** _(Matter)_, or **BD_ADDR** _(Bluetooth)_.
* **Logic:** We track the physical "fingerprint" of the radio chip to ensure security persists even if the network assigns a new IP.

---

## II. [VAPT](/vapt/) _(Vulnerability & Penetration Testing)_

Expert analysis of the "Attack Surface" using a multi-round probing methodology.

### **Port Scanner & Patch Audit**
* **Process:** A minimum of **2 rounds** of testing.
* **Logic:** We identify open logical ports and cross-reference OS versions against known vendor security advisories (CVEs).
* **Purpose:** To close unnecessary entry points and ensure critical security patches are active.

### **CVSS Score** _(Severity Rating)_
The Common Vulnerability Scoring System _(CVSS)_ is the global industry standard for assessing risk.
* **None (0.0):** No security impact.
* **Low (0.1 – 3.9):** Minor risk; usually requires local physical access.
* **Medium (4.0 – 6.9):** Significant risk; patching required in the next maintenance cycle.
* **High (7.0 – 8.9):** Serious threat; exploit is likely possible with remote tools.
* **Critical (9.0 – 10.0):** Immediate threat; high probability of remote compromise or data loss.

---

## III. IAM _(Identity & Access Management)_

Auditing **who** can enter your systems and **what** they are permitted to do once inside.

### **Principal Identity & Auth Method**
* **Identity:** The unique username, email, or service account name.
* **Method:** The mechanism used for entry: Password-only, Token, 2FA, or Biometrics _(FaceID/Fingerprint)_.

### **MFA Bypass & Access Abuse**
* **MFA Bypass:** A technical attempt to force or trick the system into skipping the Second Factor _(2FA/MFA)_ during login.
* **Brute Force:** Testing the system's "Counter-Measures" _(e.g., account lockouts)_ after multiple failed login attempts.

### **Privilege Escalation** _(Low-to-High)_
* **Audit Logic:** We test if a standard user _("Low Level Admin")_ can increase their own permissions to "Upper Admin" via system flaws or misconfigurations.

### **Random Access** _(Service‑Dependent Memory Access Test)_

* **Definition:** Attempts to access memory or protected system areas through exposed services or misconfigured daemons.
* **Audit Logic:** This test is only applicable when the system exposes interfaces that allow indirect memory interaction.
* **Purpose:** To identify unintended access paths that bypass normal authentication flows.

---

## IV. [DRP](/drp/) _(Disaster Recovery Planning)_

Ensuring "Business Continuity" by following the industry-standard **3-2-1 Backup Rule**.

### **The 3-Media Strategy**
We audit three distinct layers of data redundancy:
1.  **1st Media:** Local, high-speed recovery _(e.g., NAS/Internal Drive)_.
2.  **2nd Media:** On-site secondary hardware _(e.g., External SSD/Tape)_.
3.  **Remote:** Off-site cloud or encrypted remote storage _(e.g., S3/Off-site Server)_.

### **Test Recovery**
* **Logic:** A backup is considered a **failure** if it has not been tested.
* **Validation:** We record the result of the most recent "Restore Test" to prove the data is actually usable in a crisis.

---

## V. [HA](/ha/) & [HAH](/hah/) _(Automation & Healthcare)_

Auditing the reliability, interference, and privacy of "Smart" and "Medical" environments.

### **Signal Integrity** _(LQI / RSSI)_
* **Definition:** Measurement of radio strength _(Link Quality)_ for wireless sensors.
* **Criticality:** Essential for Healthcare _(HAH)_ to ensure "Fall Detection" or "Heart Monitors" remain connected.

### **Safety Logic**
* **Definition:** The "If-This-Then-That" behavioral rules of the home.
* **Transparency:** Defines exactly what triggers an alarm if a security boundary is crossed.

### **Telemetry Audit** _(Egress)_
* **Definition:** Analysis of "What is sent to the internet."
* **Logic:** Identifying if a device is leaking private data _(telemetry)_ to external clouds without the user's consent.