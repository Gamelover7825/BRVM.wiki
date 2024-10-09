![](https://github.com/Gamelover7825/BRVM/blob/main/resources/brvm_logo_large.png)

The **Briar Rose Gaming Virtual Machine** (short: **BRVM**) is an experience of videogame emulation on Android smartphones and tablets. The project is based on emulator applications and Termux packages that run **IBM PC compatible applications** using Linux and Wine. The goal of the project is to optimize the emulators for **maximum stability and performance** with **minimum RAM usage** in a **specific range of videogames**.

The main versions of BRVM optimized for Adreno GPU are based on Termux packages, usually **Mobox**. For Mali GPU, **modifications of ExaGear Windows Emulator** are sometimes being made by the project, but currently have major compatibility and performance issues.

## Development of the first stable release (2.8)
The project development has been started in **summer 2021**, as experimenting with emulation of **Shrek 2: The Game** by **KnowWonder** and **Hard Truck 2: King of the Road** by **SoftLab-Nsk** on Android. Those two games were successfully run on **ExaGear Windows Emulator** by **Eltechs**, using the earliest versions of **VirGL Overlay** by **mittorn**, on **Redmi Note 9 Pro**.

Many other games on ExaGear, **either froze or crashed at startup**, especially on **mid-range Snapdragon processors**.

Until winter 2021-2022, games run using VirGL, were **full of graphical bugs** on **Adreno GPUs**, and **showed a black screen** on **Mali GPUs**.
### VirtIO-GPU
In spring 2022, **VirtIO-GPU** (**Turnip + Zink + VirGL** drivers) was **the only way** to play **Hard Truck 2: King of the Road** and **Shrek 2: The Game**, **without graphical bugs**, on **unrooted Android devices**.

Initially, that driver pack for ExaGear, was developed in **summer 2021** by **Grima04** as **VTest Launcher**, and worked **only on rooted devices**, but later some Chinese bloggers made it working **without root** by modifying the **Linux distribution inside ExaGear**.

Games run in VirtIO-GPU had **no more than 15 frames per second** during gameplay.
### VirGL Mesa and Turnip + Zink drivers for ExaGear by alexvorxx - versions 1.0 to 2.0.10
In summer 2022, developer **alexvorxx** updated the VirGL Mesa and Turnip + Zink libraries for ExaGear, fixed thousands of graphical bugs in emulated games. Some time later, **the earliest ExaGear-based versions of BRVM**, **1.0**, **1.1** and **2.0**, ran **Shrek 2: The Game** and **Hard Truck 2: King of the Road**, **at almost full speed**, on **Redmi Note 9 Pro**. Some parts of the **Need for Speed** series by **EA Games** (Most Wanted, Carbon), were also run, but with **completely disabled audio**, otherwise they would **freeze up after a minute of gameplay** on mid-range Snapdragon processors.

Some slightly improved versions, **2.0.5**, **2.0.5.1** and **2.0.10**, were released in the end of 2023. ExaGear-based BRVM has major compatibility issues on Adreno, but some lightweight games work on Mali better than on Box86/64. In October 2024, an alternative system image was made for BRVM **2.0.5.1**.
### Emulating Windows games in Termux using PRoot prefix - versions 2.1 to 2.1.4
In spring 2023, some developers created scripts that install **Box86/64** and **Wine** on **Termux**. The projects are **Box4Droid** by **Herick75**, **Box64Droid** by **Ilya114**, and **Termux-box** by **olegos2**. They ran **Need for Speed: Most Wanted** and **Need for Speed: Carbon**, with **original audio**, and **without freezes, on Redmi Note 9 Pro and Xiaomi Pad 5**. Also, **Grand Theft Auto: San Andreas** by **Rockstar Games**, became playable, at almost full speed, with reduced traffic, and **high-poly character or vehicle mods**.

Some builds of the Termux scripts have been also attached to the BRVM project in August-September 2023 as versions **2.1** and **2.1.1**. The **2.1.4** version, released in February 2024, was the first version with playable FPS in **Grand Theft Auto IV** and some other heavy games.
### Emulating Windows games in Termux using glibc prefix - versions 2.5 to 2.8
In autumn 2023, developer **JeezDisReez** created a Termux package **glibc** that allows to run Box86/64 and Wine natively on Android. It was firstly used in **Pipetto-crypto**'s **Androbox** project (BRVM **2.5**) and the updated version of **Ilya114**'s **Box64Droid** (BRVM **2.5.1**).

Some time later, the **Termux-box** developer, **olegos2**, created a glibc version of his project, named **Mobox**, and found the correct dynamic recompiler settings for some games that were unplayable before. The **BioShock dilogy**, on Mobox, including the **2.6** and **2.7** versions of BRVM, based on it in **winter 2023-24**, became playable on midrange Snapdragon SoCs at **almost full speed**, using **DXVK prior to 0.96** for the first part running in **DirectX 10** mode, and **DXVK 1.10.3 or above** for the second part running in **DirectX 9** mode.

On **March 20, 2024**, the updated version of BRVM, **2.8**, ran Grand Theft Auto IV at higher FPS than 2.1.4, and also **greatly reduced freezes** in **Need for Speed: Underground 2** with mods. That version was marked as **the first stable release** on **April 16, 2024**, all outdated versions were deleted, and all new development versions are placed into a separate repository.

## New stage of development
The development version **2.16**, based on the **WoW64 variant** of olegos2's Mobox project, released in May 2024, started to run **Grand Theft Auto V** and **BioShock Remastered**, with very low graphic settings, to greatly reduce crashes. On **6 GB RAM** devices, such heavy games still have crash issue.

In June 2024, **Need for Speed: Rivals** and **Need for Speed: Most Wanted (2012)** were run on version **2.16** with much higher FPS than on 2.8. Currently, those games have several issues such as **bugged on-screen controls** and **low stability on 6 GB RAM**.

In July 2024, a variant of the version 2.8 **for Mali GPU** was released, but currently it runs only a few lightweight games at playable FPS.

In August 2024, a new development version **2.8.1** was released, based on an older version of Mobox. Compared to 2.8, it breaks some games, for example, **Need for Speed: Underground 2** is unstable when playing with mods, and many heavy games run slowly. But **BioShock** does no longer have broken textures.

In September-October 2024, **some more experimental pre-configured games** were uploaded to the development repository. Those games have **major compatibility issues** on BRVM, but you can play them on a physical PC, or try another emulator, **Winlator**, **MiceWine** or **Horizon** for example.

## Project Name and Logo
### Name Origin
The project name is based on one of the favorite fairy tale characters of the main developer's childhood, **Sleeping Beauty**. In German, she is named **Dornröschen**, which means **Little Briar Rose**.
### Old Logo
![](https://github.com/Gamelover7825/BRVM/blob/main/resources/oldlogo_small.png)

The logo prior to version 2.0 features Sleeping Beauty from **Shrek the Third**, a **2007 DreamWorks animated film**, in **sepia** and **grayscale** effects.

### New Logo
![](https://user-images.githubusercontent.com/44730743/262770045-99e5da16-9d12-4d04-9473-4d3393e98482.gif)

The logo since version 2.0.5 features Sleeping Beauty from Shrek the Third, together with **Snow White, from the same film**, in original colors. It is set in the virtual machine as the default desktop wallpaper.