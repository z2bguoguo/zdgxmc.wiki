# Zdgx Mod 教程

---

目录

---

* [安装并配置Mod](#1-安装Mod)

* [配置更新数据获取的链接](#2-配置更新数据获取的链接)

## 1. 安装并配置Mod

---

1. 选择适合版本的Mod，然后将Mod放入mods文件夹。

2. 运行一遍Minecraft，将会弹出提示框如下图所示，点击确定将会关闭Minecraft。
   
   ![1.png](D:\mc\modzhizuo\zdgx\文档\1.png)

3. 打开Minecraft目录会发现名为zdgx的文件夹，进入文件夹，会有名为json.json的文件。

4. 用记事本或其他软件打开json.json文件，应该看到如下方所示的内容。
   
   ```json
   {
       "address":"",
       "AutoUpdate":true,
       "enable":true,
       "loder":"Fabric",
       "GameVersionName":"1.19.2"
   }
   ```

5. 修改`address`的内容为更新数据获取的链接。
   
   `AutoUpdate`用于控制本Mod是否执行自己更新。
   
   `enable`用于控制是否启用本Mod。
   
   `loder`和`GameVersionName`为Mod自动获取的信息，最好不要修改。

6. 保存json.json文件，重新启动Minecraft本Mod就会启动

# 2. 配置更新数据获取的链接

---

1. Mod的更新数据获取的链接应为只有数据的网页，并且采用json的形式，如下所示。
   
   ```json
   [
       {
           "method":"direct",
           "filename":"...",
           "download":"..."
       },
       {
           "method":"curseforge",
           "filename":"....",
           "modid":"...",
           "modname":"..."
       }
   ]
   ```

2. `method`为控制下载模式，目前有`direct`普通模式，和`curseforge`从curseforge下载的模式。
+ 普通模式
  
  - `filename`为文件名，如`Zdgx.jar`，更新目前采用判断文件名是否更改来判断更新。
  
  - `download`为下载地址，用于在更新的时候下载Mod。

+ curseforge模式
  
  - `filename`为文件名，如`Zdgx.jar`，更新目前采用判断文件名是否更改来判断更新。
  
  - `modid`是Mod的`Project ID` 如下图所示
    
    ![2.png](D:\mc\modzhizuo\zdgx\文档\2.png)
  
  - `modname`为下载时的名字，如下图所示
    
    ![3.png](D:\mc\modzhizuo\zdgx\文档\3.png)
