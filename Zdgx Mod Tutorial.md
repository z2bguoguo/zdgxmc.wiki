# directory

* [Install and configure the Mod](#1-install-and-configure-the-mod)

* [Configure the link to update the data acquisition](#2-configure-the-link-to-update-the-data-acquisition)

* [Quickly create links to update data fetch](#3-Quickly create links to update data fetch)

# 1. Install and configure the Mod

1. Select the Mod that fits the version, and then place the Mod in the MODS folder.

2. Running Minecraft once will bring up a pop-up box like the one below. Clicking OK will close Minecraft.
   
   ![1.png](images/1.png)

3. When you open the Minecraft directory, you will find a folder named ZDGX. When you enter the folder, you will find a file named json.json.

4. When you open the json.json file with Notepad or other software, you should see something like the following.
   
   ```json
   {
       "address":"",
       "AutoUpdate":true,
       "enable":true,
       "loder":"Fabric",
       "GameVersionName":"1.19.2"
   }
   ```

5. The introduction of key
   
   | key             | introduce                                                           |
   |:--------------- |:------------------------------------------------------------------- |
   | address         | Update the link for data acquisition                                |
   | AutoUpdate      | Controls whether this Mod performs its own update                   |
   | enable          | Controls whether this Mod is enabled                                |
   | loder           | Mod automatically gets the information, it is best not to modify it |
   | GameVersionName | Mod automatically gets the information, it is best not to modify it |

6. Save the json.json file and restart the Minecraft book Mod

# 2. Configure the link to update the data acquisition

1. The Mod's update data fetch link should be a data-only web page, in JSON form, as shown below.
   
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

2. `method`To control the download mode
   
   | mode       | introduce                  |
   | ---------- | -------------------------- |
   | direct     | Normal mode                |
   | curseforge | Downloaded from curseforge |
   
   1. direct mode
      
      | key      | introduce                                                                                                |
      | -------- | -------------------------------------------------------------------------------------------------------- |
      | filename | File names, such as ` Zdgx.jar `, are currently updated by determining whether the file name has changed |
      | download | Download address, used to download mods when updating                                                    |
   
   2. curseforge mode
      
      | key      | introduce                                                                                             |
      | -------- | ----------------------------------------------------------------------------------------------------- |
      | filename | File names, such as`zdgx.jar`, are currently updated by determining whether the file name has changed |
      | modid    | Is the Mod`Project ID`![2.png](images/2.png)                                                          |
      | modname  | The name of the Mod when downloaded![3.png](images/3.png)                                             |

# 3. Quickly create links to update data fetch

1. Open the link[https://z2bguoguo.github.io/zdgxmc/](https://z2bguoguo.github.io/zdgxmc/).

2. In`选择mods文件夹`Select the MODS folder.

3. In`github或者其他的链接`Input links such as，`http://github.com/z2bguoguo/mczdgx/raw/main/`.

4. Click on the`提交`.

5. Json is automatically generated in the right box, and you can copy it.
