# Brute Force Login Investigation 

## 1. Case Overview

**Platform:** TryHackMe

**Room:** Windows Logging for SOC

**Category:** Endpoint Investigation

**Difficulty:** Easy

## 2. Initial Access

I was given a Virtual Machine.

I had a file **Practice-Security.evtx** consisting of some windows events.

## 3. Endpoint Investigation

### Event logs 

14 unsuccessful attempts of login followed by one successful login.

**Timestamp:** 2025-05-17 22:53:26 UTC

The successful login was in User : Administrator.

They also created a user with access to log back in.

## 4. Security Detection

There were no actions mentioned by the security.

We need to configure the security properly.

## 5. Observations

It was a brute force attack with password guessing. They attempted 14 unsuccessful logins and than after the successful login. The adversary made a new user and gave him access of two groups.  

## 6. Incident response

- Isolate compromised systems
- Disable affected accounts
- Reset credentials
- Revoke active sessions to stop further access
- Identify and remove backdoors
- Restore affected systems
- Strengthen security controls
- Continuously monitor for re-entry.

## 7. Tools and Techniques

- TryHackMe
- Virtual Enviorment
- Event Viewer
- Endpoint detection analysis

## Report

[View Investigation Report](./REPORT.md)

