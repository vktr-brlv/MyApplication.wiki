Welcome to the MyApplication wiki!
Installation guide.
1. Idea setup
 - Download and Install AndroidStudio-3.0.x
 - Idea Tuning:
    1. Help - Edit custom VM options
```
-Xms1024m
-Xmx8000m
-XX:ReservedCodeCacheSize=1240m
-XX:+UseConcMarkSweepGC
-XX:SoftRefLRUPolicyMSPerMB=50
-XX:+UseCompressedOops
-XX:+HeapDumpOnOutOfMemoryError
-Dsun.io.useCanonCaches=false
-Djava.net.preferIPv4Stack=true
-Djna.nosys=true
-Djna.boot.library.path=

-da
-Dawt.useSystemAAFontSettings=lcd
-Dsun.java2d.renderer=sun.java2d.marlin.MarlinRenderingEngine
```
    2. File - Setting - Build - Compiler

2. Setup android on VirtualBox

3. cd ~/Android/Sdk/platform-tools

4. ./adb connect 127.0.0.1

5. Run App