Welcome to the mqtt wiki!

### Environment: 
Linux Centos

# MQTT Source: Mosquitto
### Step 1:
`yum install gcc`
`yum install gcc-c++`
`yum install cmake`
`yum install openssl-devel //mosquitto默认支持openssl`

### Step 2:
`wget http://mosquitto.org/files/source/mosquitto-1.4.4.tar.gz`
`tar -xzvf mosquitto-1.4.4.tar.gz`
`cd mosquitto-1.4.4`

### Step 3: 模块说明，如果不安装以下模块，需要在编译前将config.mk文件中的相应模块选项关闭
1. WITH_SRV  启用c-areas库的支持，一个支持异步DNS查找的库
`wget http://c-ares.haxx.se/download/c-ares-1.10.0.tar.gz`
`tar xvf c-ares-1.10.0.tar.gz`
`cd c-ares-1.10.0`
`./configure`
`make`
`sudo make install`
2. WITH_UUID  启用lib-uuid支持，支持为每个连接的客户端生成唯一的uuid
`yum install libuuid-devel`
3. WITH_WEBSOCKETS  启用websocket支持
`wget https://github.com/warmcat/libwebsockets/archive/v1.3-chrome37-firefox30.tar.gz`
`tar zxvf v1.3-chrome37-firefox30.tar.gz`
`cd libwebsockets-1.3-chrome37-firefox30`
`mkdir build; cd build;`
`cmake .. -DLIB_SUFFIX=64`
`make install`

### Step 4:  Compile And Install
`cd 至mosquitto目录`
`cmake .`
`make`
`make install `

### Step 5: Launch
`mosquitto -c /etc/mosquitto/mosquitto.conf -d`