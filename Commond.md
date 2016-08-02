# linux OS  C    
## 安装Steam`
```
cd /root
mkdir steam
cd steam

wget http://media.steampowered.com/client/steamcmd_linux.tar.gz
tar -xvzf steamcmd_linux.tar.gz
rm steamcmd_linux.tar.gz
```
## 启动Steam
```
./steamcmd.sh
```
## 登录并安装游戏
```
./steamcmd.sh +login 用户名 密码 +force_install_dir /starbound/ +app_update 211820 validate +quit
```
+login 用户名 密码   登录

+force_install_dir /starbound/  创建下载文件夹

+app_update 211820 validate  下载指定游戏     211820 游戏ID

+quit 退出

## 启动游戏服务器
```
cd /home/Steam/Starbound/linux64
screen -S starbound -d -m ./starbound_server
```