# AsyncNmapScanner  
Class for executing background nmap scans.  
  
## Instantiation  
Instantiating `AsyncNmapScanner` has the same `kwargs` as the `NmapScanner` class, you can find them [here](https://github.com/cblopez/nmapthon/wiki/NmapScanner). But this one has an optional extra `kwargs` parameter:  
- `mute_errors`: A boolean type parameter, `False` by default. If set to `True`, the AsyncNmapScanner wont show fatal errors when executing. **It is not recommended to set it to** `True` **because it hides scan errors, but in case you need it, you can use it.**  
  
## Example  
```python  
import nmapthon as nm  
  
async_scanner = nm.AsyncNmapScanner(targets='10.126.65.0/23', ports='21,22,100-200', arguments='-sV -n -T4')  
  
# Async Scanner with error muting  
async_scanner = nm.AsyncNmapScanner(targets='192.168.1.30', arguments='-A -T4', mute_errors=True)
```
