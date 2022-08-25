## Nokia AAA 20 installation

Nokia 20 requires OpenJDK 8. In order to be able to use JDK11, some of the garbage collection settings need to be changed. In the file `run/aaa-exec.cfg` change the line that reads

```
-verbosegc -XX:+PrintGCDetails -XX:+PrintGCDateStamps -gclog -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 XX:+PrintClassHistogramBeforeFullGC -XX:+PrintClassHistogramAfterFullGC
```

to simply
```
-verbosegc -XX:+PrintGCDetails -gclog 
```

Our license of Nokia AAA 20 does not support diameter tool

## Nokia AAA 18 installation

Install OpenJDK 8

```
sudo apt-get install openjdk-8-jdk
```

Check that the java 8 alternative appears as available, and enable it

```
sudo update-alternatives --display java
sudo update-alternatives --set java /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
```


