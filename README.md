# API Security Risk Analysis (Task 3)

## Overview
- This project is part of a Cyber Security Internship Task focused on analyzing API security risks
- The objective is to identify common API vulnerabilities, assess their impact, and suggest remediation strategies
- This project simulates a real-world API security audit performed by security analysts

## API Tested
- JSONPlaceholder (Public Test API)
- https://jsonplaceholder.typicode.com

## Scope & Ethics
- Only public/demo API was tested
- Only read-only requests (GET) were used
- No exploitation or attack techniques were performed
- Analysis was conducted within ethical and legal boundaries

## Tools Used
- Postman
- Browser Developer Tools
- MS Word / PDF

## Methodology
- Reviewed API documentation
- Tested endpoints using Postman
- Analyzed responses and headers
- Identified security risks
- Classified severity levels (High / Medium)
- Mapped findings to OWASP API Security Top 10
- Suggested remediation strategies

## Key Findings

### No Authentication
- API endpoints are accessible without login or API keys
- Allows unrestricted access to all data

### Excessive Data Exposure
- Sensitive user data such as email, phone, and address is exposed
- Violates data minimization principles

### Missing Authorization
- User-specific data can be accessed without permission checks
- Leads to unauthorized data access

### No Rate Limiting
- Unlimited requests can be sent to the API
- Can lead to abuse or denial-of-service conditions

### Lack of Pagination
- Large datasets are returned in a single response
- Enables bulk data extraction

## OWASP Mapping
- API1: Broken Object Level Authorization
- API2: Broken Authentication
- API3: Excessive Data Exposure
- API4: Lack of Resources & Rate Limiting

## Project Structure
- README.md
- API_Security_Risk_Analysis_Report.pdf
- screenshots/
  - users.png
  - user1.png
  - posts.png
  - comments.png

## Screenshots
- users.png → Exposed user data
- user1.png → Missing authorization
- posts.png → No pagination
- comments.png → Data exposure and no rate limiting

## Disclaimer
- This analysis was performed on a public demo API intended for testing and learning purposes
- The API does not implement security controls by design
- No exploitation or harmful activity was performed

## Author
- Vanishka Satardekar