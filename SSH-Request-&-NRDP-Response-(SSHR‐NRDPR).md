
# SSHR-NRDPR
Agent-less monitoring plugin for NagiosXI that uses a single Windows_SSH service to request Windows LCD Metrics (CPU Utilization, Memory Utilization, Disk Utilization) and Service Status that are returned individually to NagiosXI via NRDP.

![SSHR-NRDPR Workflow](https://github.com/SNapier/check_sshr_nrdpr/blob/main/wikifiles/images/check_sshr_nrdpr-flow.PNG)

## NagiosXI Unconfigured Objects
On first execution the response service checks will appear in the Unconfigured Objects Wizard Queue
![SSHR_NRDPR Unconfigured Objects](https://github.com/SNapier/check_sshr_nrdpr/blob/main/wikifiles/images/sshr_nrdpr_nrdp_unconfigured.PNG)
