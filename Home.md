# About the Briar Rose Gaming Virtual Machine

The **Briar Rose Gaming Virtual Machine** (short: **BRVM**) is an experience of videogame emulation on Android smartphones and tablets. The goal of the project is to optimize **ExaGear-like emulators**, which are **Wine-based Android apps** and **Termux packages** that run applications designed for Microsoft Windows, **for specific videogames**.

## What does the project consist of
The project includes **modified ExaGear-like emulators** with some **defaulted settings required by specific game engines**, and some **slightly modified copies of PC games**, that are pre-configured for **ExaGear-like emulators**, usually **specific versions of BRVM**.

## Project History
The project development has been started in **July 2021**, as experimenting with emulation of **Shrek 2: The Game** by **KnowWonder** and **Hard Truck 2: King of the Road** by **SoftLab-Nsk** on Android. These two games were successfully run on early versions of **VirGL Overlay** by **mittorn** on **Redmi Note 9 Pro** using **ExaGear Windows Emulator** by **Eltechs**. Before December 2021, they were full of artifacts on Adreno GPUs, and showed a black screen on Mali GPUs.
### VirtIO-GPU
In January-March 2022, VirtIO-GPU was **the only way** to play Hard Truck 2: King of the Road and Shrek 2: The Game on an unrooted Redmi Note 9 Pro without artifacts. Initially it was called **VTest Launcher** and was developed by **Grima04**, was working only on rooted devices, but later some Chinese developers made it working **without root** by modifying the **Linux distribution inside ExaGear**. Games run in VirtIO-GPU had **no more than 15 frames per second** during gameplay.
### VirGL Overlay 0.0.7 and Turnip + Zink 11.06.2022 by alexvorxx | BriarRoseVM 1.0 - 2.0
In June 2022, **alexvorxx** created graphic libraries for ExaGear by fixing thousands of bugs which caused artifacts in emulated games. In July 2022, the first pre-release builds of BRVM successfully run some games **at full speed** on **Redmi Note 9 Pro**, such as **Hard Truck 2: King of the Road**, including **beta 4.x-5.x versions** by **ValuSoft**, **Shrek 2: The Game**, and **Need for Speed** games released between 2003 and 2006 by **EA Games**. Until spring 2023, the Need for Speed series required **disabling audio** to **prevent freezing on mid-range Qualcomm Snapdragon processors**, caused by **well-known bugs of ExaGear**.
### Games that run on old and ultrabudget devices | BriarRoseVM 2.0.5
On ultra low-end (Cortex-A53) smartphones, **Hard Truck 2 beta 5.3** and **Shrek 2: The Game**, with lowered graphics configuration, were run at 15 to 20 frames per second, on **Galaxy J7 2016**, with **Astrako**'s custom **Project Treble based firmwares**. To save space in a 16GB storage, a lightweight **standalone 2.0.5 version** of BRVM has been released.
### Emulating Windows games in Termux | BriarRoseVM 2.1 - 2.1.1
Developers **Herick75**, **Ilya114** and **olegos2** created Termux scripts that install **Box86/64** and **Wine** on Android devices. Those projects allowed to play original 2003-2006 **Need for Speed** titles (EA Games) and **Grand Theft Auto: San Andreas** (Rockstar Games) without freezes, at full speed, and also with **high-poly character and vehicle mods**, on mid-range Snapdragon processors. Such games as **BioShock 2** by **2K Games** and **Grand Theft Auto IV** by **Rockstar Games**, were still unplayable on mid-range Snapdragon processors. In August 2023, some Box64-based projects have been also attached to BRVM.
### Winlator
Developer **brunodev85** created another Box64- and Wine-based emulator, in August 2022, with a modified ExaGear frontend. Some time later, a blogger **FoxRain** created a modification named **Winlator AFEI 1.1.14** with fixes for memory leaks on 6 GB RAM devices. It successfully ran **BioShock**, **BioShock 2** and **Grand Theft Auto IV** on **Redmi Note 9 Pro** and **Xiaomi Pad 5**. Winlator is not attached to the BRVM project because it is hardcoded, but the versions 1.0 and AFEI 1.1.14 are uploaded to the repository as **non-BRVM alternatives**.
### glibc prefix for Termux - BriarRoseVM 2.5 - 2.6
Developer **JeezDisReez** created a package that allows to run Box86 / Box64 and Wine natively on Android. Some games began to work much faster than before. User **olegos2** who developed the **Termux-box** and **Mobox** scripts, found the correct Box64 settings for heavier Unreal Engine games. The BioShock dilogy, on the Mobox-based **BriarRoseVM 2.6** release, became playable on midrange Snapdragon SoCs at **almost full speed**, using **DXVK 0.96** for the first part running in DirectX 10 mode, and **DXVK 2.2.4-gplasync** for the second part running in DirectX 9 mode.

## Project Name and Logo
### Old Logo
![](https://github.com/Gamelover7825/BRVM/blob/main/resources/oldlogo_small.png)

The project name and logo are based on a popular French fairy tale, **La Belle au bois dormant**, published by Charles Perrault in 1697, which is known in English as **Sleeping Beauty**. The Brothers Grimm named it **Dornröschen**, which can be translated into English as **Little Briar Rose**. The logo prior to version 2.0 features one of the favorite characters of the main developer's childhood, **Sleeping Beauty** from **Shrek the Third**, a **DreamWorks animated film**, in **sepia** and **grayscale** effects.

### New Logo
![](https://user-images.githubusercontent.com/44730743/262770045-99e5da16-9d12-4d04-9473-4d3393e98482.gif)

The logo since version 2.0.5 features **Sleeping Beauty** and **Snow White** from **Shrek the Third**, in original colors. It is set by default in BRVM since version 2.0.5 as a desktop wallpaper.
