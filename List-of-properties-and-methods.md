# List of properties, setters and methods  
  
## NmapScanner  
Here is a complete list of attributes and methods from the ´NmapScanner´ class.  
  
### NmapScanner: Properties  
| Property  | Return type | Description |  
| --------- | ----------- | ----------- |  
| `name` | `str`, `None` | Name of the scanner, `None` if no name was set on instantiation. |    
| `targets` | `str`, `list`, `None`  | Targets specified to scan, depending on the type used to specify them. |  
| `ports` | `str`, `None`  | Ports in string format, even if they were set using a `list`. |  
| `scan_arguments` | `str`, `None` | Arguments set on instantiation (`arguments=#whatever`) or by `arguments(args)` setter. |  
| `start_timestamp`* | `str`, `None` | Timestamp from the time when the scan started. |  
| `start_time`* | `str`, `None` | Human readable time and hour when the scan started. |  
| `end_timestamp`* | `str`, `None` | Timestamp from the time when scan finished. |  
| `end_time`* | `str`, `None` | Human readable time and hour when the scan finished. |  
| `exit_status`* | `str`, `None` | Nmap's exit status. |  
| `args`* | `str`, `None` | Nmap scanning sentence. (From nmap, not explicitly the arguments of the user. |  
| `summary`* | `str`, `None` | Scan summary. |  
| `version`* | `str`, `None` | Nmap version used. |  
| `tolerant_errors`* | `str`, `None` | Errors that happened during the scan, but let it finish. |  
| `scanned_protocols_info`* | `dict`, `None` | Dictionary containing simple information about services scanned. |  
| `finished` | `bool` | Flag set to `True` if scanner was executed and done, `False` if not |  
  
__*Need to execute the__ `run()` __method before using this property, otherwise it will return__ `None` __.__ 
  
  
### NmapScanner: Setters  
| Setter  | Value type | Description |  
| ------- | ---------- | ----------- |  
| `name` | `str` | Set the name of the scanner | 
| `ports` | `str`, `list` | Set the ports to scan |  
| `targets` | `str`, `list` | Set the targets` IPs to scan |  
| `arguments` | `str` | Set the arguments to use by the scan. No `-p`, `-v` or `-d` allowed |  
  
  
### NmapScanner: Methods  
| Method | Return type | Description |  
| ------ | ----------- | ----------- |  
| `run()` | - | Start scanning. |  
| `raw_data()`* | `dict` | Return a complex dictionary containing all the output information (**not recommended**). |  
| `scanned_hosts()`* | `list` | Return a list of all hosts that responded to the scan. |  
| `non_scanned_hosts()`* | `list` | Return a list of all hosts that did not respond to the scan. |  
| `state(host:str)`* | `str` | Return the state of a given host. |  
| `reason(host:str)`* | `str` | Return the reason of why a given host has such state. | 
| `all_protocols(host:str)`* | `generator` | **Yield** all the protocols scaned for a given host. |  
| `scanned_ports(host:str, protocol:str)`* | `list` | Return a list of all scanned ports for a given host and protocol. |  
| `non_scanned_ports(host:str, protocol:str)`* | `list` | Return a list of all scanned ports for a given host and protocol. |  
| `hostnames(host:str)`* | `list` | Return a list of all hostnames from a given host. |  
| `os_matches(host:str)`* | `generator` | **Yield** every `(os_match, accuracy)` for a given host. |  
| `os_fingerprint(host:str)`* | `str`, `None` | Return the OS Fingerprint for a given host, `None` if not scanned or was not found. |  
| `most_accurate_os(host:str)`* | `list` | Return a list of all OS matches with maximum accuracy. |  
| `service(host:str, protocol:str, port:str,int)`* | `Service`, `None` | Return a `Service` instance representing the service running on a port, for a given host and protocol. `None` if no service was found. |  
| `standard_service_info(host:str, protocol:str, port:str,int)`* | `tuple` | Return a tuple containing the service name and service version information. Returns `(None, None)` if none of them were found. | 
| `port_scripts(host:str, protocol:str, port:str,int)`* | `generator` | **Yield** every `(script_name, script_output)` for every script launched against a port, for a given host and protocol. |  
| `host_scripts(host:str)`* | `generator` | **Yield** every `(script_name, script_output)` for every script launched against a given host. |  
| `trace_info(host:str)`* | `generator` | **Yield** one `TraceHop` instance, representing a Traceroute hop, for every hop gathered. |  
  
__*Need to execute the__ `run()` __method before using this method, otherwise it will raise `NmapScanError`__.__  
  
## AsyncNmapScanner  
Here is a complete list of attributes and methods from the ´AsyncNmapScanner´ class.  
  
### AsyncNmapScanner: Properties
The `AsyncNmapScanner` class has the same properties as the `NmapScanner` class.  
  
### AsyncNmapScanner: Methods  
The `AsyncNmapScanner` class has the same methods as the `NmapScanner` class, plus the following:  
  
| Method  | Return type | Description |  
| ------ | ----------- | ----------- |  
| `is_running()`* | `bool` | Returns `True` if the scan is running, `False` if not. |  
| `wait()`* | - | Freezes the application execution until the scan finishes. |  
| `finished_successfully()` | `bool` | Returns `True` if the scan was launched and it has finished successfully, `False` if not. |  
| `fatal_error()`* | `NmapScanError` | Returns the `Exception` raised on the scan execution, in case `finished_successfully()` is `False` and the `mute_errors=True` `kwarg` was used. |  
  
__*Need to execute the__ `run()` __method before using this method.__  