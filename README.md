# Sentinel
CS433 Databases Final Project

# Description
Sentinel is a browser-based webapp that allows companies to manage security incidents and reports using a familiar ticketing system.
Depending on Access control among four unique roles, users can create tickets, add comments, escalate ticket status, etc.

# Design
- Webapp front end - works in any browser
- Flask-powered Python middle-man server - securely connects the frontend to a postgresql database
- Postgresql database - 3NF database following standard normalization protocol, developed in pgadmin4
