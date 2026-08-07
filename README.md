\# OSINT Investigation \& Intelligence Gathering Report



\*\*Author:\*\* Ahmed Yasser Aziz

\*\*Intern ID:\*\* CA0207

\*\*Organization:\*\* CRYPTONIC AREA

\*\*Date:\*\* 23 July 2026



\## 📌 Executive Summary

This repository contains the findings of an Open Source Intelligence (OSINT) and reconnaissance investigation conducted against the online casino gaming platform chicken-road2.app. The objective was to map the target's external digital footprint, identify associated infrastructure, and evaluate its baseline security posture.



\## 🎯 Target Overview

\* \*\*Primary Domain:\*\* chicken-road2.app

\* \*\*Nature of Business:\*\* Online Casino Game / Betting Platform

\* \*\*Hosting / CDN Provider:\*\* Vercel (Hosting) / Cloudflare (CDN \& WAF)

\* \*\*Technology Stack:\*\* Next.js, React, HTML5



\## 🛠️ Scope \& Methodology

The investigation primarily utilized Passive OSINT techniques to gather data within a defined scope. A comprehensive suite of tools was employed:

\* \*\*CLI Tools:\*\* whois, dig, curl, openssl, jq, WhatWeb, and theHarvester.

\* \*\*Web Services:\*\* ICANN Lookup, Certificate Transparency (CT) logs, SSL Labs, SecurityHeaders.com, and the Wayback Machine.

\* \*\*Active Scanning:\*\* One limited, authorized active step (directory fuzzing via ffuf) was performed on the `/go/` path.



\## 🚨 Key Security Observations

\* \*\*High Severity:\*\* Potential SSRF / Open Redirect on the `/go/render/{url}` endpoint.

\* \*\*Medium Severity:\*\* Support for Deprecated TLS (TLS 1.0, TLS 1.1) and missing HTTP Security Headers.

\* \*\*Low Severity:\*\* Missing SPF/DMARC records and unsigned DNSSEC delegation for the corporate domain (inout-games.com).



\## 📄 Full Report

For detailed findings, raw evidence, and remediation recommendations, please refer to the attached PDF report: OSINT\_Investigation\_Report\_chicken-road2(1).pdf.

