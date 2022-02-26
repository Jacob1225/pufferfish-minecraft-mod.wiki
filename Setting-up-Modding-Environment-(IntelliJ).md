_Note: Steps shown were done on Windows 10. Setup on other operating systems may differ._
<br>_This installation guide is for Forge 1.12.2 - 14.23.5.2859. It uses Java JDK 1.8u311 and IntelliJ IDEA Community Edition 2021.3.2._
_<br> If errors occur, check if you have other versions of Java JDK installed (they may conflict). Perform a clean installation of all software._

# Step 1: Install Java JDK
- Minecraft 1.12.x runs on **Java JDK 1.8**. Download and install [jdk-8u311](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html). (Default installation is acceptable)
- Need to set path to JDK 1.8. 
**Start Menu** > (Search) **Edit the system environment variables** > **Advanced** > **Environment Variables...** > Select the variable called '**Path**' under the **System variables** table > **Edit...** > **New** > (Type file location of installed JDK 1.8) **C:\Program Files\Java\jdk1.8.0_311\bin** > **OK**

![image](https://user-images.githubusercontent.com/97997007/155825709-3ca8fd8f-9fb5-499d-993f-9e972a9c0f78.png)

![jdk_setup1](https://user-images.githubusercontent.com/97997007/155825763-df5d25be-52e7-4a87-ab8d-3fa60fb1a343.png)

![jdk_setup2](https://user-images.githubusercontent.com/97997007/155825968-de197aab-2138-4540-ab00-a8fdd54b442f.png)

![jdk_setup3](https://user-images.githubusercontent.com/97997007/155825972-04e80b75-3d9f-4ec9-8c6d-47c82624a5b8.png)


# Step 2: Install IntelliJ IDE
- Download and install [IntelliJ IDEA Community Edition 2021.3.2](https://www.jetbrains.com/idea/download/). (Default installation is acceptable. NOTE: DO NOT CHECK '**Add "bin" folder to the PATH**')


# Step 3: Download mod project folder
- See GitHub repository for the latest mod version


# Step 4: Build mod with Gradle
- Open IntelliJ for the first time and select **Projects** > **Open** > (Find the build.gradle file in the mod directory) Example: **.../pufferfish-minecraft-mod/teamPufferFish/build.gradle** > **OK** > **Open as Project** > **Trust Project**
<br> The builds could take a couple minutes.

![image](https://user-images.githubusercontent.com/97997007/155826379-6b667364-714e-4b67-8f8e-9a53462ed170.png)

_What a successful build should look like:_
![image](https://user-images.githubusercontent.com/97997007/155826454-860ba86e-a9b3-4063-9ba5-40db5b66978f.png)

- Expand the **Gradle** tab on the top right side of the screen and navigate to **teamPufferFish** > **Tasks** > **fg_runs** > **genIntellijRuns** (Double-click to execute)

![ide_setup1](https://user-images.githubusercontent.com/97997007/155826576-e0253579-eed9-4247-ae14-3f42af164155.png)

_What a successful build should look like:_
![image](https://user-images.githubusercontent.com/97997007/155826586-d1d1293b-1d94-4ea0-84b5-21786466c533.png)


# Step 5: Run mod
- Double-click '**runClient**' in the same Gradle tab to launch Minecraft Forge 1.12.x with mods. ENJOY!

![ide_setup2](https://user-images.githubusercontent.com/97997007/155826700-dd5f981f-2a7b-4598-9506-4cd2e66cd80a.png)

![image](https://user-images.githubusercontent.com/97997007/155826743-07483a2a-b68a-4ffd-9487-2a572c497c79.png)
