# Welcome to the FinancialTraining-Burkina Faso wiki!

This contains the code base for the FFH Financial Training app in the different Local languages in BurkinaFaso!

Currently included languages are;
1. Moore
2. Nuni
3. NongSaaya Moore
4. NongSaaya Lyele

### All audio an Video content are contained in the app but video content can be managed by adding files in the phone memory or sdcard and toggling the **"Load video files from sdcard"** switch in the main activity's options menu.

![Main Activity Image](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498589785273.png?raw=true)


**There are 2 ways to update the video contents;**

1. By copying video files to the phone memory or sdcard 
2. By adding the video files in a google drive folder and setting up a sync service which syncs the videos into the phone memory or sdcard (this allows for remote management and internet connection is required to sync)



## Folder structure
The FFH Financial training app contains **7 main sections** (1-7) which plays an audio file on-click. Each section has **5 sub-sections (1-5)** which also play audio files on-click except **sub-section 2**. 

**Sub-section 2** in each of the 7 main **sections** play .mp4 video files on-click. 

For each of the languages, the video files are located in their respective folders (Named in Sentence Case using the language as folder name) located in a root folder named FFH.





### Folder structure as seen in Google Drive

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/imagecapture1.png?raw=true)

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/imagecapture2.png?raw=true)





### 1. Copying video files to the phone memory or sdcard

Just as seen in Google Drive, the folder structure remains the same for the phone memory ie;

**Your sdcard ----> FFH ----> (Various folders named according to specific language in sentence case) ----> In each and every language folder containing video files named video1 to video7 for the 7 main sections.**

Videos can be copied to these locations and will automatically be be loaded in the app when the **"Load video files from sdcard"** switch is toggled.





### 2. Loading videos from Google drive
After setting up the folder structure in Google Drive and adding the content, a sync service must be setup. Google drive does not have a built in sync service so a third party app must be downloaded. One simple app called **DriveSync** just does the job!

Download and install DriveSync from the Google PlayStore:
[DriveSync](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)



**Setting up a SyncService**

1. Open drive sync and click on the **Connect to Google Drive** button 

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586600451.png?raw=true)


2. Select your google drive account and click on OK to authenticate

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586622979.png?raw=true)



3. After authentication, select the **Choose What to Sync** button

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586634572.png?raw=true)


4. Select the **Let me create my own folder pair button**


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586650674.png?raw=true)


 
5. In the **Folder Pair** activity, click on the **Local folder in device** edittext


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586663350.png?raw=true)


6. Select your local folder named **FFH** if folder does not exist, click on the upper right folder icon to create one and name it FFH


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586675817.png?raw=true)


7. After clicking the FFH folder, click on the **SELECT** button 


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586686583.png?raw=true)



8. Click on the **Remote folder in Google Drive** edittext


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498646709154.png?raw=true)



9. Locate the folder **FFH** in Google drive and click on it

![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586703621.png?raw=true)


10. After clicking the FFH folder in Drive, click on the **SELECT** button 


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586733082.png?raw=true)



11. Change the **Sync method** field to **Download only** and click on save


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586749935.png?raw=true)


12. All set! Drive sync will automatically start syncing the content from Google Drive to device and anytime there's an update in Drive. Internet connection is required! 


![](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498586766802.png?raw=true)
