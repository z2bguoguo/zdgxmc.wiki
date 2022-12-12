# Directory

- [Install and configure the Mod](#1-Install-and-configure-the-Mod)

- [Configure the link to get the update data](#2-Configure-the-link-to-get-the-update-data)

- [Quickly create a link to update the data fetch](#3-Quickly-create-a-link-to-update-the-data-fetch)

# 1. Install and configure the Mod

1. Select the appropriate version of the Mod, and then put the Mod into the mods folder.

2. Run Minecraft once and a prompt box like the one below will pop up. Click OK to close Minecraft.
   
   ![1.png](images/1.png)

3. Open the Minecraft directory and you will find a folder named zdgx. If you enter the folder, you will find a file named json.json.

4. If you open the json.json file with Notepad or other software, you should see the following contents. (It is normal that the order is different.)
   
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

5. Introduction to Keys
   
   | Key             | Introduce                                                                                                                                                                        |
   |:--------------- |:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | address         | Update the link to get the data                                                                                                                                                  |
   | AutoUpdate      | Controls whether this Mod performs its own updates                                                                                                                               |
   | enable          | Controls whether to enable this Mod                                                                                                                                              |
   | loder           | Mod automatically acquired information, it is best not to modify                                                                                                                 |
   | GameVersionName | Mod automatically acquired information, it is best not to modify                                                                                                                 |
   | Timeout         | The timeout period when the Mod detects its own updates                                                                                                                          |
   | Asynchronous    | Control whether the Mod startup mode is multi-threaded operation, after closing the game will not run with this Mod, but will wait for the Mod to run after continue to execute. |

6. Save the json.json file and restart Minecraft. This Mod will launch

# 2. Configure the link to get the update data

1. The link to the Mod's updated data should be a data-only web page, in the form of json, as shown below.
   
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

2. `method`To control the download mode
   
   | Mode       | Introduce                   |
   | ---------- | --------------------------- |
   | direct     | Common mode                 |
   | curseforge | Download it from curseforge |
   
   1. direct mode
      
      | Key      | Introduce                                                                               |
      | -------- | --------------------------------------------------------------------------------------- |
      | filename | File name, such as`Zdgx.jar`, using md5 to detect the update, so can remain unchanged   |
      | download | Download address, used to download mods at update time                                  |
      | md5      | md5 updates of Mod files are currently determined by determining whether md5 is changed |
   
   2. curseforge mode
      
      | Key      | Introduce                                                                               |
      | -------- | --------------------------------------------------------------------------------------- |
      | filename | File name, such as`Zdgx.jar`, using md5 to detect the update, so can remain unchanged   |
      | modid    | It's Mod`Project ID`![2.png](images/2.png)                                              |
      | modname  | The name of the Mod when it is downloaded![3.png](images/3.png)                         |
      | md5      | md5 updates of Mod files are currently determined by determining whether md5 is changed |

# 3. Quickly create a link to update the data fetch

1. Open a link[https://z2bguoguo.github.io/zdgxmc/](https://z2bguoguo.github.io/zdgxmc/)。

2. in`选择mods文件夹`Select the mods folder.

3. in`github或者其他的链接`Enter a link like,`http://github.com/z2bguoguo/mczdgx/raw/main/`.

4. Click on the`提交`.

5. json is automatically generated in the right box. You can copy it.
