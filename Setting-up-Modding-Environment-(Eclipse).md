_Note: Steps shown were done on Windows 10. Setup on other operating systems may differ._
<br>_This installation guide is for Forge 1.16.5 - 36.2.20. It uses Java JDK 1.8u311 and Eclipse IDE 4.16._
<br>_If errors occur, check if you have other versions of Java JDK installed (they may conflict). Perform a clean installation of all software._

# Step 1: Install Java JDK
- Minecraft 1.12.x runs on **Java JDK 1.8**. Download and install [jdk-8u311](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html). (Default installation is acceptable)
- Need to set path to JDK 1.8. 
**Start Menu** > (Search) **Edit the system environment variables** > **Advanced** > **Environment Variables...** > Select the variable called '**Path**' under the **System variables** table > **Edit...** > **New** > (Type file location of installed JDK 1.8) **C:\Program Files\Java\jdk1.8.0_311\bin** > **OK**

![image](https://user-images.githubusercontent.com/97997007/155825709-3ca8fd8f-9fb5-499d-993f-9e972a9c0f78.png)

![jdk_setup1](https://user-images.githubusercontent.com/97997007/155825763-df5d25be-52e7-4a87-ab8d-3fa60fb1a343.png)

![jdk_setup2](https://user-images.githubusercontent.com/97997007/155825968-de197aab-2138-4540-ab00-a8fdd54b442f.png)

![jdk_setup3](https://user-images.githubusercontent.com/97997007/155825972-04e80b75-3d9f-4ec9-8c6d-47c82624a5b8.png)


# Step 2: Install Eclipse IDE

- Download and install [Eclipse 2020-06 (4.16)](https://www.eclipse.org/downloads/packages/release/2020-06/r). 
<br>Select '**Eclipse IDE for Java Developers**'. (Default installation is acceptable, accept any unsigned files)

![image](https://user-images.githubusercontent.com/97997007/155827878-33d81e71-b43a-4b86-a7bb-8f1928939583.png)

_Make sure the selected JDK matches the one we installed in Step 1:_

![image](https://user-images.githubusercontent.com/97997007/155827883-4a126e78-7d7e-45f7-af02-1c452d283e24.png)


# Step 3: Download mod project folder
- See GitHub repository for the latest mod version, download the main in ZIP format on your machine. 
![image](https://user-images.githubusercontent.com/32903394/158038441-0b2385ed-63ef-45fc-8498-f6a19aefa72a.png)


Un-zip the folder in your work directory and import the project [Step 4]

- Or preferably clone the repository by Eclipse, and then open it as a project.
The following steps demonstrate the process in detail: 
1. Copy the repository in your clipboard.
2. On the Eclipse under Git repository tab, select "Clone a Git Repository"
  
![image](https://user-images.githubusercontent.com/32903394/158038292-a58ded1e-0a63-4132-8bab-3ac4a8b53325.png)

The repository info will be populated in the opened window, you would need to add your Github user name and password and press NEXT

![image](https://user-images.githubusercontent.com/32903394/158038568-435229b9-f8ac-40ae-8cb8-18b519051732.png)

Eclipse will choose a default git location under your user account to clone the repository, if no change needed press Finish.

![image](https://user-images.githubusercontent.com/32903394/158038609-305cf539-5bd0-4b8d-b03d-586f73fac9f1.png)

It will take some time to clone a local copy on your machine.

![image](https://user-images.githubusercontent.com/32903394/158038633-55f9deac-23d5-4cfc-85b2-53c7ce78241e.png)


# Step 4: Build mod with Gradle
- Launch Eclipse and select a workspace or use the default.
- Select **File** > **Import...** > **Gradle** > **Existing Gradle Project** > **Next** > **Browse...** > (Find the mod directory) **.../pufferfish-minecraft-mod/teamPufferFish** > **Finish**
<br> The project folder may take some time to import.

![image](https://user-images.githubusercontent.com/97997007/155828366-d42069c6-efe3-41a4-af80-9b7b4a0eabc4.png)

![image](https://user-images.githubusercontent.com/97997007/155828409-9a4b4450-36ae-4249-bc05-b2bcc9e494f7.png)

- Click on the **Gradle Tasks** tab and navigate to **teamPufferFish** > **fg_runs** > **genEclipseRuns** (Double-click to execute)

![ide_setup1_eclipse](https://user-images.githubusercontent.com/97997007/155828794-2f1172d7-5d25-4d3c-8338-5795a21cb1be.png)

_What a successful build should look like:_

![image](https://user-images.githubusercontent.com/97997007/155828499-5f73c945-9cc1-4cdc-b96e-bf112acd7e30.png)

- Go back to the **Gradle Tasks** tab and navigate to **teamPufferFish** > **ide** > **eclipse** (Double-click to execute)

![ide_setup2_eclipse](https://user-images.githubusercontent.com/97997007/155828852-7183b091-1c87-422e-b6e0-2b1c98ee3329.png)

_What a successful build should look like:_

![image](https://user-images.githubusercontent.com/97997007/155828521-23f5d364-458a-46ae-b525-7f04f389b8cb.png)


# Step 5: Run mod
- In the **Gradle Tasks**, navigate to ****teamPufferFish**** > **fg_runs** > **runClient** (Double-click to execute) to launch Minecraft Forge 1.12.x with mods. ENJOY!

![ide_setup3_eclipse](https://user-images.githubusercontent.com/97997007/155828805-bbef8c01-6519-48e1-bd4a-126063e2db84.png)

![image](https://user-images.githubusercontent.com/97997007/158010655-d07403b5-cc9a-4552-b796-a245ada1bdb2.png)