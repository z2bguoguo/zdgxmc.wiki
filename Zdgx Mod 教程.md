# 目录

* [安装并配置Mod](#1-安装Mod)

* [配置更新数据获取的链接](#2-配置更新数据获取的链接)

* [快速创建更新数据获取的链接](#3-快速创建更新数据获取的链接)

# 1. 安装并配置Mod

1. 选择适合版本的Mod，然后将Mod放入mods文件夹。

2. 运行一遍Minecraft，将会弹出提示框如下图所示，点击确定将会关闭Minecraft。
   
   ![1.png](images/1.png)

3. 打开Minecraft目录会发现名为zdgx的文件夹，进入文件夹，会有名为json.json的文件。

4. 用记事本或其他软件打开json.json文件，应该看到如下方所示的内容（顺序有差异属于正常现象）。
   
   ```json
   {
       "address":"",
       "AutoUpdate":true,
       "enable":true,
       "loder":"Fabric",
       "GameVersionName":"1.19.2",
       "Timeout":1000,
       "Asynchronous":true
   }
   ```

5. 键的介绍
   
   | 键               | 介绍                                                      |
   |:--------------- |:------------------------------------------------------- |
   | address         | 更新数据获取的链接                                               |
   | AutoUpdate      | 控制本Mod是否执行自己更新                                          |
   | enable          | 控制是否启用本Mod                                              |
   | loder           | Mod自动获取的信息，最好不要修改                                       |
   | GameVersionName | Mod自动获取的信息，最好不要修改                                       |
   | Timeout         | Mod在检测自身更新的时候的超时时长                                      |
   | Asynchronous    | 控制Mod的启动方式是否为多线程运行，关掉后游戏将不会和本Mod一同运行，而是会等待Mod运行完毕后继续执行。 |

6. 保存json.json文件，重新启动Minecraft本Mod就会启动

# 2. 配置更新数据获取的链接

1. Mod的更新数据获取的链接应为只有数据的网页，并且采用json的形式，如下所示。
   
   ```json
   [
       {
           "method":"direct",
           "filename":"...",
           "download":"...",
           "md5":"..."
       },
       {
           "method":"curseforge",
           "filename":"....",
           "modid":"...",
           "modname":"...",
           "md5":"..."
       }
   ]
   ```

2. `method`为控制下载的模式
   
   | 模式         | 介绍            |
   | ---------- | ------------- |
   | direct     | 普通模式          |
   | curseforge | 从curseforge下载 |
   
   1. direct模式
      
      | 键        | 介绍                                  |
      | -------- | ----------------------------------- |
      | filename | 文件名，如`Zdgx.jar`，采用md5检测更新，所以可以保持不变了 |
      | download | 下载地址，用于在更新的时候下载Mod                  |
      | md5      | Mod文件的md5，更新目前采用判断md5是否更改来判断更新      |
   
   2. curseforge模式
      
      | 键        | 介绍                                      |
      | -------- | --------------------------------------- |
      | filename | 文件名，如`Zdgx.jar`，更新目前采用判断文件名是否更改来判断更新    |
      | modid    | 是Mod的`Project ID`![2.png](images/2.png) |
      | modname  | Mod下载时的名字![3.png](images/3.png)         |
      | md5      | Mod文件的md5，更新目前采用判断md5是否更改来判断更新          |

# 3. 快速创建更新数据获取的链接

1. 打开链接[https://z2bguoguo.github.io/zdgxmc/](https://z2bguoguo.github.io/zdgxmc/)。

2. 在`选择mods文件夹`选择mods文件夹。

3. 在`github或者其他的链接`输入链接如，`http://github.com/z2bguoguo/mczdgx/raw/main/`。

4. 点击`提交`。

5. 右侧框中会自动生成json，复制即可。
