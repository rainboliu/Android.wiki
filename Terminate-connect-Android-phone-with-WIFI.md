# Terminate connect Android phone with WIFI  
* Connect phone with USB  
* View phone IP (make sure that the phone connected to internet)  
```
    adb shell ifconfig  
```   
* Reset port:  
```
    adb tcpip 55555
```   
* Connect with IP  
```
    adb connect IP:PORT  
```  
like this:  
```  
    adb connect 10.46.32.22:5555  
```  