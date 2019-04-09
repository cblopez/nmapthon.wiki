# NmapScanner  
#### **Every method must be called after** `run()` **or an** `NmapScanError` **will be raised.**
## Get hosts information  
After running the scan, we can execute two primary methods to obtain the hosts from the scan:  
- `scanned_hosts()`: Returns a list of scanned hosts.  
- `non_scanned_hosts()`: Returns a list with all the hosts that where specified on `targets` but did not appear on the nmap output, which means that they were not scanned.  



