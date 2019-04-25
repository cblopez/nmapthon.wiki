# List of properties, setters and methods  
  
## NmapScanner  
Here is a complete list of attributes and methods from the ´NmapScanner´ class.  
  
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
  
__*Need to execute the__ `run()` __method before using this property, otherwise they will all return__ `None`__.__