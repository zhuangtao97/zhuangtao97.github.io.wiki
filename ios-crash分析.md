Welcome to the zhuangtao97.github.io wiki!
### ios crash分析
#### 1，找到已经发布版本的 appName.app appName.app.dSYM(在archive中show in finde，显示包内容，可以找到.app  .dSYM文件)以及crash文件，crash文件可以通过应用程序崩溃是上传服务器，如果集成了三方服务也可以通过第三方平台获取。

#### 2，保证.app  .dSYM .crash文件的UUID一致。验证方式：
    dwarfdump —uuid appName.app/appName（查询二进制的UUID）
 #### 示例：
    zhuangtaodeMacBook-Pro-2:crash zhuangtao$ dwarfdump --uuid dyxy.app/dyxy
    UUID: 909F7736-D208-3898-9F04-A9E0A6B46011 (armv7) 
    UUID: E333BC24-ABEA-300A-AC7F-10A2C0D4EDC7 (arm64)
#### 查看xx.app.dSYM文件的uuid的方法，在terminal中输入命令：
    dwarfdump —uuid appName.app.dSYM
    UUID: 909F7736-D208-3898-9F04-A9E0A6B46011 (armv7) 
    UUID: E333BC24-ABEA-300A-AC7F-10A2C0D4EDC7 (arm64) 
#### .crash 文件的UUID即是 Binary Images:中第一行<>中的UUID e333bc24abea300aac7f10a2c0d4edc7
#### Binary Images:
0x00000001000b8000 - 0x00000001003ebfff dyxy arm64  <e333bc24abea300aac7f10a2c0d4edc7> /var/containers/Bundle/Application/CA5AB4C2-CC86-4ED5-80B0-13D776F710B0/dyxy.app/dyxy
0x000000018b6d4000 - 0x000000018b6f0fff libc++abi.dylib arm64  <5dc5ba28cfa43f838099049d17ba9ec6> /usr/lib/libc++abi.dylib
0x000000018b6f4000 - 0x000000018bad1fff libobjc.A.dylib arm64  <85f3b59b96243690b138ce96e663bf4b> /usr/lib/libobjc.A.dylib
0x000000018bb51000 - 0x000000018bb80fff libdispatch.dylib arm64  <0217363bf6cc340e8479a985bd29c9ac> /usr/lib/system/libdispatch.dylib
0x000000018bba8000 - 0x000000018bc24fff libsystem_c.dylib arm64  <4fada8fe23433d16a6bfd9ef0cc6ee2b> /usr/lib/system/libsystem_c.dylib
0x000000018bc76000 - 0x000000018bc9afff libsystem_kernel.dylib arm64  <98ea0e581e203a67a8436a5bbba44e35> /usr/lib/system/libsystem_kernel.dylib
0x000000018bd5a000 - 0x000000018bd63fff libsystem_pthread.dylib arm64  <a9496f189b713c25962a892a4b055b2b> /usr/lib/system/libsystem_pthread.dylib
0x000000018cb6e000 - 0x000000018ceeffff CoreFoundation arm64  <719044f95fe23ee0ab14504def42b100> 
#### 3，以上准备工作做完以后，在xcode中找到symbolicatecrash。目录在/Applications/Xcode.app/Contents/SharedFrameworks/DVTFoundation.framework/Versions/A/Resources/symbolicatecrash（xcode9.1）如果没有，执行：find /Applications/Xcode.app -name symbolicatecrash -type f 找到symbolicatecrash的路径。
,copy出来放到你操作的任意文件夹下。
#### 4，配置symbolicatecrash执行环境：在Terminal中执行  export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer/
#### 5 cd到你放置symbolicatecrash的目录下，执行 ./symbolicatecrash crash.crash(注意路径) appName.app.dSYM > crash.log.
#### 6 ok ，可以在crash.log 中看到符号化过后的crash日志了，可以看到具体crash的方法名和具体的行数