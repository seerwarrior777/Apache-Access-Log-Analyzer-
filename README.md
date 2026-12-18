# Apache-Access-Log-Analyzer-
Tool for generating synthetic Access Logs to test error handling and pipelines
OVERVIEW - This tool generates synthetic access logs to simulate realistic server traffic, formatted for easy ingestion into Splunk and alerts. 
Contents and Structure - synthetic_apache_access_logs_500_clean.log – Dataset containing 500 synthetic Apache access log entries.

README.md – Project overview, dataset information, and analysis findings.

Dataset Features

The synthetic dataset includes:

500 Apache access log entries.

Multiple source IP addresses.

HTTP GET and POST requests.

HTTP status codes, including 200, 204, 302, 400, 401, 403, 404, and 429.

Normal web traffic and suspicious requests.

Simulated failed authentication attempts.

SQL injection test patterns.

Reconnaissance attempts targeting potentially exposed resources.

Security Analysis

The dataset provides opportunities to identify and investigate:

Repeated requests from individual IP addresses.

Unauthorized and forbidden access attempts.

Suspicious URL patterns.

Possible SQL injection activity.

Requests targeting administrative pages and exposed configuration files.

Unusual HTTP response patterns.

Learning Objectives

This project helps develop foundational skills in:

Understanding Apache access logs.

Recognizing HTTP methods and status codes.

Identifying suspicious web requests.

Examining source IP addresses and request patterns.

Developing basic security investigation skills.

Preparing log data for SIEM ingestion and analysis.

Dataset Disclaimer

All logs and IP addresses in this project are synthetic and intended for educational purposes. They do not represent actual attacks, real malicious activity, or real server traffic.

Future Improvements

Import the dataset into Splunk.

Create searches to identify repeated failed login attempts.

Develop alerts for suspicious HTTP requests.

# Apache Access Log Analysis Findings

## 1. Project Overview

This document summarizes the analysis of 500 synthetic Apache access log entries. The purpose of this exercise was to examine web server activity, identify suspicious HTTP requests, recognize potential attack patterns, and understand how access logs can support basic security investigations.

## 2. Dataset Summary

| Category | Finding |
|---|---:|
| Total log entries | 500 |
| Unique source IP addresses | 13 |
| GET requests | 373 |
| POST requests | 127 |
| SQL injection markers in URL paths | 66 |
| Authentication-related 401 and 429 responses | 25 |

All records are synthetic and intended for educational purposes.

## 3. HTTP Status Code Analysis

The following HTTP response codes were identified:

| Status Code | Count | Description |
|---|---:|---|
| 200 | 276 | Successful request |
| 204 | 44 | Successful request with no response body |
| 302 | 26 | Redirect |
| 400 | 35 | Bad request |
| 401 | 18 | Unauthorized |
| 403 | 62 | Forbidden |
| 404 | 32 | Requested resource not found |
| 429 | 7 | Too many requests |

### Observations

- HTTP 200 responses represented the majority of server activity.
- HTTP 403 responses indicated requests that the server refused.
- HTTP 401 responses represented unauthorized requests.
- HTTP 429 responses indicated that the server was limiting requests.
- HTTP 400 and 404 responses included rejected or unsuccessful resource requests.

A response code alone does not establish whether an attack succeeded. Additional investigation is necessary.

## 4. Source IP Address Analysis

The dataset contained 13 unique source IP addresses.

The highest request counts included:

| Source IP | Requests |
|---|---:|
| 203.0.113.191 | 58 |
| 192.0.2.173 | 50 |
| 198.51.100.65 | 46 |
| 198.51.100.104 | 46 |
| 203.0.113.42 | 45 |

### Observations

Examining request frequency by source IP can help identify unusual activity, repeated requests, and potential automated behavior.

However, a high request count does not automatically indicate malicious activity. IP addresses should be investigated alongside timestamps, requested URLs, HTTP methods, and response codes.

## 5. Suspicious Activity Identified

### 5.1 SQL Injection Attempts

The dataset contained 66 SQL injection markers in URL paths.

Examples of suspicious patterns included:

- `' OR 1=1`
- `UNION SELECT`
- `DROP TABLE`
- `SLEEP(5)`
- `WAITFOR DELAY`

These patterns are associated with attempts to manipulate database queries or test for SQL injection vulnerabilities.

The presence of these strings indicates attempted testing or probing. It does not prove that database access or modification occurred.

### 5.2 Reconnaissance and Resource Discovery

Requests targeted potentially sensitive paths, including:

| Requested Path | Count |
|---|---:|
| `/server-status` | 11 |
| `/.env` | 11 |
| `/wp-admin/` | 11 |
| `/phpmyadmin/` | 10 |
| `/.git/config` | 9 |
| `/admin/login` | 6 |
| `/admin/` | 5 |

These requests may indicate reconnaissance activity, where an automated client searches for exposed configuration files, administrative interfaces, or server information.

### 5.3 Authentication-Related Activity

The dataset included:

- 18 HTTP 401 responses.
- 7 HTTP 429 responses.

Repeated authentication-related requests can indicate attempts to test login access or automated authentication activity.

HTTP 429 responses may indicate that rate-limiting controls were triggered.

Further investigation would involve correlating source IP addresses, timestamps, login endpoints, and subsequent responses.

## 6. Security Interpretation

The dataset demonstrates how Apache access logs can provide useful information about web server activity.

Important investigation areas include:

- Identifying repeated requests from individual IP addresses.
- Recognizing suspicious URL parameters and SQL injection patterns.
- Monitoring unauthorized and forbidden requests.
- Detecting requests targeting potentially exposed resources.
- Examining HTTP response codes for unusual patterns.
- Correlating multiple events to establish a timeline of activity.

These techniques are useful foundations for Security Operations Center (SOC) investigations and SIEM monitoring.

## 7. Recommended Security Monitoring

Based on the activity represented in this dataset, useful monitoring improvements include:

1. Monitor repeated authentication failures.
2. Alert on unusual request rates and HTTP 429 responses.
3. Monitor requests targeting sensitive administrative and configuration paths.
4. Inspect suspicious URL parameters for potential injection attempts.
5. Correlate source IP addresses with timestamps and response codes.
6. Investigate unexpected successful responses following repeated denied requests.

## 8. Limitations

This exercise uses synthetic data and does not represent a real production environment.

The dataset demonstrates suspicious request patterns but cannot independently establish:

- Whether an account was successfully compromised.
- Whether a database was accessed or modified.
- Whether sensitive information was exposed.
- Whether a real attacker was responsible for the requests.

Additional evidence, such as application logs, authentication records, database logs, and network traffic, would be required for a real incident investigation.

## 9. Conclusion

This exercise provided practical experience examining Apache access logs and identifying common web security indicators.

The investigation covered HTTP response codes, source IP addresses, request methods, SQL injection patterns, reconnaissance activity, and authentication-related responses.

The project demonstrates foundational log analysis skills and provides a starting point for future work involving Python log parsing, Splunk searches, SIEM monitoring, and security alert development.
Build dashboards to visualize HTTP status codes and source IP activity.

Document additional investigation findings.
