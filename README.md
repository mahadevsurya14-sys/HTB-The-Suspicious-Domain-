# HTB: The Suspicious Domain

![Hack The
Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-brightgreen)
![Category](https://img.shields.io/badge/Category-OSINT-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-success)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A write-up of my investigation into the **The Suspicious Domain**
challenge on Hack The Box.

## Challenge Information

  Detail               Information
  -------------------- -----------------------
  Platform             Hack The Box
  Challenge            The Suspicious Domain
  Category             OSINT
  Difficulty           Very Easy
  XP Earned            130
  Completion Date      13 December 2026
  HTB Challenge Rank   #7547
  Status               Solved

## Objective

Investigate the suspicious domain `alexmorgan-reviews.net` and uncover
registration and contact information. The investigation also involved
reviewing DNS records, hosting infrastructure, domain history, and
website content to identify the company being targeted.

## Tools and Techniques

-   WHOIS lookup
-   RDAP and domain registration analysis
-   DNS record analysis (A, MX, TXT, and CNAME)
-   SSL certificate inspection
-   Passive DNS and domain history review
-   Website content analysis
-   OSINT correlation

## Investigation Summary

### 1. WHOIS and Registration Data

The challenge instance provided the domain's registration record. Key
details included the registrant's contact information, organization,
registration date, city, and domain status.

### 2. DNS Analysis

The DNS data contained four GitHub Pages A records. MX and CNAME records
also referenced `tempmail.com`, which helped identify the email service
used in the scenario.

### 3. Hosting and Certificate Details

The infrastructure information identified GitHub Pages as the hosting
platform. The SSL certificate and digital fingerprint details provided
additional context for the investigation.

### 4. Historical and Threat Intelligence

The timeline, archive information, passive DNS data, and shared
analytics identifier helped connect the domain with other related
domains and supported the assessment of a coordinated
review-manipulation campaign.

### 5. Website Content Analysis

The website displayed reviews for products including **TechFlow Pro X1**
and **TechFlow Analytics Suite**. Both received negative ratings, which
identified **TechFlow** as the company being targeted.

## Findings

  Question                        Finding
  ------------------------------- ----------------------------
  Q1 -- Registrant email          `alex.morgan@tempmail.com`
  Q2 -- Registrant phone          `+1-408-555-0987`
  Q3 -- Domain creation date      `2024-01-20`
  Q4 -- Registrant organization   `Morgan Tech Reviews LLC`
  Q5 -- Registrant city           `San Jose`
  Q6 -- Domain transfer status    `clientTransferProhibited`
  Q7 -- Targeted company          `TechFlow`
  Q8 -- Email service             `tempmail.com`
  Q9 -- GitHub Pages A records    `4`

## Key Takeaways

-   Learned how to interpret WHOIS registration fields.
-   Practiced analyzing DNS record types and identifying infrastructure
    relationships.
-   Understood how SSL, passive DNS, and historical records can support
    OSINT investigations.
-   Correlated website content and technical indicators to identify a
    targeted company.
-   Saw how multiple small clues can be combined into a useful
    intelligence picture.

## Completion Proof

The challenge completion screen confirmed:

-   **Challenge solved:** The Suspicious Domain
-   **HTB username:** `mahaduuu`
-   **Challenge rank:** `#7547`
-   **XP earned:** `130`
-   **Pwn date:** `13 Dec 2026`

Add your completion screenshot to this repository, for example:

`screenshots/completion.png`

## Disclaimer

This repository is for educational purposes and documents a Hack The Box
lab challenge. The findings above relate to the challenge environment
and should not be treated as verified claims about real-world
individuals, organizations, or domains.

------------------------------------------------------------------------

**Challenge completed successfully!**
