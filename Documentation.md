# Commands

## Download Files

Downloads a specified file url into a directory of your choosing!

### Parameters

|Box Name       |Type    |required?|Description          |
|---------------|--------|---------|---------------------|
| Direct URL | _string_ | ✔ | The Direct URL link containing the download to your file. This needs to be a direct link, such as "https://i.imgur.com/9clMPaY.png" or "https://github.com/SAMMISolutions/SAMMI-Official/releases/download/2022.4.2/SAMMI.2022.4.2-x64.zip"|
| Save File Directory | _string_| ✔ | Where you want your downloaded file to be saved! this is a direct path, not a relative one, so include the full filepath! (or use `global.main_directory` to get your current SAMMI directory) |
| File Name | _string_ | ❌ | Optional filename! If left blank, it will use the name and file extension in the download link.<br><br>⚠ If specifying custom filename, make sure to put the extension type at the end! |


### Example Usage 📝
#### Input:
![An example of "Download Files" usage](https://i.imgur.com/TyxeU5W.png)

#### Output:
!["Download Files" output](https://i.imgur.com/u4Zk5Mg.png)
