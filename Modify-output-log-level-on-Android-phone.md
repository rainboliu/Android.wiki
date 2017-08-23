# Modify output log level  
## View current settings  
**Command Line:**  
```
    adb shell getprop | grep log  
```
You can see the K-V pair like this:  
```
    [log.tag.Unity]: [WARN]    
```  
This means the log that tagged with Unity will be output only if its level is equal to or higher than **WARN**.  
## Modify level to INFO  
**Command Line:**  
```
    adb shell setprop log.tag.Unity INFO  
```