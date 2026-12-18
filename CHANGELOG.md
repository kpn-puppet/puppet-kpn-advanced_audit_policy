# Changelog for advanced audit policy

2025-01-15 Release 2.1.0

- Add support for Windows 2025

2025-01-14

- Update module to pe8 and pdk version to 3.4.0

Unreleased

- Identify subcategories by GUID so policies apply on hosts with a non-English
  system locale; read current state from `auditpol /backup`
- Fail when two `audit_policy` resources manage the same subcategory GUID

2024-04-25 Release 2.0.0

- Conver to PDK

2021-12-06 Release 1.2.1

- small modification for server 2022, no impact

2021-09-23 Release 1.2.0

- prepare for windows server 2022

2018-11-28 Release 1.1.0

- prepare for windows server 2019

2018-05-25 Release 1.0.3

- fix 'ensure => absent' was not working

2018-05-04 Release 1.0.2

- code checked with Rubocop
- release to Puppet Forge

2018-03-07 Release 1.0.1
Only fix metadata.json with real version

2017-04-07 Release 1.0.0

- initial commit
