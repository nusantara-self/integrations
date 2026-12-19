## Analyzers (3)

### JAMFProtect_ComplianceReport `v1.0`
Get the JAMF Protect compliance scorecard (pass/fail/disabled technical controls) for a hostname

- **Author:** Fabien Bloume, StrangeBee
- **License:** AGPL-V3
- **Data Types:** `hostname`, `fqdn`
- **Configuration:** [View config](https://github.com/TheHive-Project/Cortex-Analyzers/blob/master/analyzers/JAMFProtect/JAMFProtect_ComplianceReport.json)

### JAMFProtect_GetAlerts `v1.0`
Get recent JAMF Protect alerts (analytics matches, device control events, ...) for a hostname

- **Author:** Fabien Bloume, StrangeBee
- **License:** AGPL-V3
- **Data Types:** `hostname`, `fqdn`
- **Configuration:** [View config](https://github.com/TheHive-Project/Cortex-Analyzers/blob/master/analyzers/JAMFProtect/JAMFProtect_GetAlerts.json)

### JAMFProtect_ComputerReport `v1.0`
Get the JAMF Protect computer/device report (OS, agent version, connection status, plan, full disk access, ...) for a hostname

- **Author:** Fabien Bloume, StrangeBee
- **License:** AGPL-V3
- **Data Types:** `hostname`, `fqdn`
- **Configuration:** [View config](https://github.com/TheHive-Project/Cortex-Analyzers/blob/master/analyzers/JAMFProtect/JAMFProtect_ComputerReport.json)

---

## Responders (2)

### JAMFProtect_removeHashfromPreventList `v1.0`
Remove IOC on JAMF Protect - removes associated custom prevent list(s) containing the hash

- **Author:** Fabien Bloume, StrangeBee
- **License:** AGPL-V3
- **Data Types:** `thehive:case_artifact`
- **Configuration:** [View config](https://github.com/TheHive-Project/Cortex-Analyzers/blob/master/responders/JAMFProtect/JAMFProtect_removeHashfromPreventList.json)

### JAMFProtect_addHashtoPreventList `v1.0`
Add IOC to JAMF Protect - creates a custom prevent list for a hash

- **Author:** Fabien Bloume, StrangeBee
- **License:** AGPL-V3
- **Data Types:** `thehive:case_artifact`
- **Configuration:** [View config](https://github.com/TheHive-Project/Cortex-Analyzers/blob/master/responders/JAMFProtect/JAMFProtect_addHashtoPreventList.json)

---

## Functions (1)

### createAlertFromJAMFProtect `v1.0.0`
Ingests alerts from JAMF Protect. Extracts analytic details, host and user information, MITRE ATT&CK tags, and file/path data. The function constructs a TheHive alert, including a title, markdown-formatted description (with original alert JSON), relevant observables (IP, hostname, file, hash, URL, FQDN, URI path, user agent), MITRE ATT&CK enrichment, and a link to the JAMF alert. Handles default values and supports tagging and mapping of MITRE tactics for easier triage and investigation. For the setup in JAMF Protect, go to Configuration > Actions > *your action* > Add an HTTP data endpoint + your Authorization Header and Bearer as value

- **Source:** [View code](https://github.com/nusantara-self/strangebee-integrations/blob/main/integrations/vendors/JAMFProtect/thehive/functions/function_API_createAlertFromJAMFProtect.js)
