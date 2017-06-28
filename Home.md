# Welcome to the FinancialTraining-Burkina Faso wiki!

This contains the code base for the FFH Financial Training app in the different Local languages in Benin!

Currently included languages are;
1. Moore
2. Nuni
3. NongSaaya Moore
4. NongSaaya Lyele

### All audio an Video content are contained in the app but video content can be managed by adding files in the phone memory or sdcard and toggling the **"Load video files from sdcard"** switch in the main activity's options menu.

![Image 1](https://github.com/GrameenGhana/FinancialTraining-BurkinaFaso/blob/master/images/screener_1498589785273.png?raw=true)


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










 