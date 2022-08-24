## Nokia AAA 20 installation

Nokia 20 requires OpenJDK 8. In order to be able to use JDK11, some of the garbage collection settings need to be changed. In the file `run/aaa-exec.cfg` change the line that reads

```
-verbosegc -XX:+PrintGCDetails -XX:+PrintGCDateStamps -gclog -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 XX:+PrintClassHistogramBeforeFullGC -XX:+PrintClassHistogramAfterFullGC
```

to simply
```
-verbosegc -XX:+PrintGCDetails -gclog 
```
