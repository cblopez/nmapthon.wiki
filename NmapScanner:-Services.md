# NmapScanner  

## Service information
If service detection was performed (for example with `'-sV'` or `'-A'`), we can gather the service information for a given host, protocol and port:  
- `service(host:str, protocol:str, port:str,int)`: Get a Service instance representing the gathered information from the service, if no service information was found it returns `None`.  
- `standard_service_info(host:str, protocol:str, port:str`: **Yields** the service name and service information. The service information is a string formed by the service product, version and extarinfo. If there is no info about a particular service, two `None` values will be **yield**. If nmap has found the name of the service, but it doesnt know anything about the service information itself, this method will return the name and an empty string (`''`).  

## Service class  
Executing the function `service(host:str, protocol:str, port:int,str)` will return `None` if there is no known service, or it will return a `Service` in any other case. A `Service` object has 4 simple properties:  
- `name`: Return the name of the service.  
- `product`: Return the product running on that service.  
- `version`: Return the version of the product.  
- `extrainfo`: Return extra information about the product.  
  
We can also get all CPEs associated with that service:  
- `all_cpes`: Return a list containing all the CPEs from a service.  
  
Last but not least, we can get all the scripts information that were launched against that particular service:  
- `all_scripts`: **Yields** every script name and output from every script that was launched agaisnt that service.  
  
Service instances can be used as list objects, which allows scripts management, for example:  
- `service_instance[script_name]`: Return the output from a given script name.  
- `service_instance[script_name] = script_output`: Add a script name with an associated output.  
- `del service_instance[script_name]`: Delete every script related information for a given script name.  
  
Script instance also have a custom `__str__` method:  
- `print(str(service_instance))`: Prints all the service info in a specific way.  
