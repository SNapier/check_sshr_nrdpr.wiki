
# SSHR-NRDPR
Agent-less monitoring plugin for NagiosXI that uses a single Windows_SSH service to request Windows LCD Metrics (CPU Utilization, Memory Utilization, Disk Utilization) and Service Status that are returned individually to NagiosXI via NRDP.

![SSHR-NRDPR Workflow](https://github.com/SNapier/check_sshr_nrdpr/blob/main/wikifiles/images/check_sshr_nrdpr-flow.PNG)

## Script Execution
When the trigger service runs, the Python3 Wrapper will execute the embedded PowerShell on the remote host to gather and evaluate the metrics against the thresholds provided and send the payload to the NRDP server provided. 

`.\sshr_nrdpr.ps1 -nrdpurl "192.168.1.138/nrdp" -nrdptoken "token!" -cpuwarn 80 -cpucrit 90 -memwarn 80 -memcrit 90 -diskwarn 90 -diskcrit 95 -services "winrm,spooler" -servicecrit Stopped`

The embedded PowerShell will exit with the response code, total number of services processed by the NRDP Server and the Nagios StateIDs of 0=OK or 2=Critical.

`OK: 5 checks processed,0`

The Python Wrapper echos this response for the trigger service output.

## NagiosXI Unconfigured Objects
On first execution the response service checks will appear in the Unconfigured Objects Wizard Queue
![SSHR_NRDPR Unconfigured Objects](https://github.com/SNapier/check_sshr_nrdpr/blob/main/wikifiles/images/sshr_nrdpr_nrdp_unconfigured.PNG)
