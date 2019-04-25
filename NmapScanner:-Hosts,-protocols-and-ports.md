# NmapScanner  
#### **Every method must be called after** `run()` **or an** `NmapScanError` **will be raised.**
## Get hosts information  
After running the scan, we can execute two primary methods to obtain the hosts from the scan:  
- `scanned_hosts()`: Returns a list of scanned hosts.  
- `non_scanned_hosts()`: Returns a list with all the hosts that where specified on `targets` but did not appear on the nmap output, which means that they were not scanned.  
  
To get the **hostnames** associated with a particular host:  
- `hostnames(host:str)`: Returns a list with all the hostnames from a host.

Having the scanned hosts, we can get their state, reason and scanned protocols:  
- `state(host:str)`: Returns the state of a given host.  
- `reason(host:str)`: Returns the reason why the host has a certain state.  
- `all_protocols(host:str)`: **Yields** every protocol scanned for a given host.  

For a given host and protocol, we can also get the scanned and non scanned ports, plus their state:  
- `scanned_ports(host:str, protocol:str)`: Return a list of scanned ports for a given host and protocol.  
- `non_scanned_ports(host:str, protocol:str`: Return a list of non scanned ports for a given host and protocol.  
- `port_state(host:str, protocol:str, port:str,int)`: Return the state and reason from a port.  

**These host, protocol and port related methods are just to enumerate. Head to the next sections to see more complex ones.**  

### Host information example  
```python
import nmapthon as nm

scanner = nm.NmapScanner(targets=['127.0.0.1', '192.168.1.99'], ports=[1,101], arguments='-sT')  
scanner.run()

# Get hosts that responded the scan
host_that_responded = scanner.scanned_hosts()

# Loop through protocols, for every scanned host and get other information
for host in host_that_responded:
    # Get state, reason and hostnames
    print("Host: {}\tState: {}\tReason: {}".format(host, scanner.state(host), scanner.reason(host))    
    for hostname in scanner.hostnames(host):
        print("Hostname: {}".format(hostname))
    # Get scanned protocols
    for proto in scanner.all_protocols(proto):
        # Get scanned ports
        for port in scanner.scanned_ports(host, proto): 
            state, reason = scanner.port_state(host, proto, port)
            print("Port: {0:<7}State:{1:<9}Reason:{2}'.format(port, state, reason))



```