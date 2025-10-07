# Detection and Removal of Suspicious Browser Extensions

## Overview
This repository contains documentation for a cybersecurity lab task focused on identifying and removing suspicious or potentially harmful browser extensions. Browser extensions can enhance functionality but may also pose security risks if malicious or overly intrusive. This task demonstrates a systematic approach to auditing browser extensions using Firefox.

## Objective
- Identify potentially harmful or suspicious browser extensions.
- Remove suspicious extensions to maintain a secure browser environment.
- Document the review process and findings.

## Tools Used
- Web Browser: Firefox
- Operating System: Any (tested on Windows/Linux/Kali)

## Methodology
1. Open Firefox on the system.
2. Navigate to the Add-ons Management page: `about:addons`.
3. Review all installed extensions, checking for:
   - Unknown or unverified developers
   - Excessive permissions
   - Unexpected browser behavior
4. Disable extensions individually to monitor their impact.
5. Remove extensions identified as suspicious or harmful.
6. Restart the browser to apply changes.
7. Document the extensions found and any actions taken.

## Results
- Extensions reviewed:
  - Cookie-Editor: Safe, used to view and edit cookies.
  - FoxyProxy Standard: Safe, used to manage proxy settings.
  - Wappalyzer: Safe, used to identify web technologies.
- No extensions were removed, as all were legitimate and posed no security risk.

## Conclusion
Regularly auditing browser extensions is crucial to ensure a secure browsing environment. All extensions installed in this task were verified as safe. This lab reinforces the importance of monitoring browser add-ons for security hygiene.
