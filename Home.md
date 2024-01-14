![](https://github.com/Gamelover7825/BRVM/blob/main/resources/brvm_logo_large.png)

The **Briar Rose Gaming Virtual Machine** (short: **BRVM**) is an experience of videogame emulation on Android smartphones and tablets. The goal of the project is to optimize **ExaGear-like emulators**, which are **Wine-based Android apps** and **Termux packages** that run applications designed for Microsoft Windows, **for specific videogames**.

## What does the project consist of
The project includes **modified ExaGear-like emulators** with some **defaulted settings required by specific game engines**, and some **slightly modified copies of PC games**, that are pre-configured for **ExaGear-like emulators**, usually **specific versions of BRVM**.

## Project History
The project development has been started in **summer 2021**, as experimenting with emulation of **Shrek 2: The Game** by **KnowWonder** and **Hard Truck 2: King of the Road** by **SoftLab-Nsk** on Android. Those two games were successfully run on **ExaGear Windows Emulator** by **Eltechs**, using the earliest versions of **VirGL Overlay** by **mittorn**, on **Redmi Note 9 Pro**. Many other games on ExaGear, **either froze or crashed at startup**, especially on **mid-range Snapdragon processors**. Until winter 2021-2022, games run using VirGL, were **full of graphical bugs** on **Adreno GPUs**, and **showed a black screen** on **Mali GPUs**.
### VirtIO-GPU
In spring 2022, **VirtIO-GPU** (**Turnip + Zink + VirGL** drivers) was **the only way** to play **Hard Truck 2: King of the Road** and **Shrek 2: The Game**, **without graphical bugs**, on **unrooted Android devices**. Initially, that driver pack for ExaGear, was developed in **summer 2021** by **Grima04** as **VTest Launcher**, and worked **only on rooted devices**, but later some Chinese bloggers made it working **without root** by modifying the **Linux distribution inside ExaGear**. Games run in VirtIO-GPU had **no more than 15 frames per second** during gameplay.
### VirGL Mesa 21 and Turnip + Zink 11.06.2022 by alexvorxx | BriarRoseVM 1.0 - 2.0.10
In summer 2022, developer **alexvorxx** updated the VirGL Mesa and Turnip + Zink libraries for ExaGear, fixed thousands of graphical bugs in emulated games. Some time later, **the earliest ExaGear-based versions of BRVM** (1.0 - 2.0), ran **Shrek 2: The Game** and **Hard Truck 2: King of the Road**, **at almost full speed**, on **Redmi Note 9 Pro**. Some parts of the **Need for Speed** series by **EA Games** (Most Wanted, Carbon), were also run, but with **completely disabled audio**, otherwise they would **freeze up after a minute of gameplay** on mid-range Snapdragon processors. In autumn 2023, those releases of BRVM were still needed for some games, and got updates to **2.0.5** and **2.0.10**, with greatly reduced OBB size.
### Emulating Windows games in Termux | BriarRoseVM 2.1 - 2.1.1
In spring 2023, some developers created scripts that install **Box86/64** and **Wine** on **Termux**. The projects are **Box4Droid** by **Herick75**, **Box64Droid** by **Ilya114**, and **Termux-box** by **olegos2**. They ran **Need for Speed: Most Wanted** and **Need for Speed: Carbon**, with **original audio**, and **without freezes, on Redmi Note 9 Pro and Xiaomi Pad 5**. Also, **Grand Theft Auto: San Andreas** by **Rockstar Games**, became playable, at almost full speed, with reduced traffic, and **high-poly character or vehicle mods**. Some builds of the Termux scripts have been also attached to BRVM in autumn 2023. Many games released later than in 2006 were still unplayable on mid-range Snapdragon processors.
### Winlator
In summer 2023, developer **brunodev85** created another Box64- and Wine-based emulator, with an ExaGear-like frontend. It successfully ran **Grand Theft Auto IV** with empty city mod on **Redmi Note 9 Pro** and **Xiaomi Pad 5**. Some time later, a blogger **FoxRain** created a modification named **Winlator AFEI 1.1.14** with fixes for memory leaks on 6 GB RAM devices. Winlator is not attached to the BRVM project because some of its components are hardcoded, but the versions 1.0 and AFEI 1.1.14 have been uploaded to the BRVM repository as **alternatives needed for some games**.
### glibc prefix for Termux | BriarRoseVM 2.5 - 2.7
In autumn 2023, developer **JeezDisReez** created a Termux package **glibc** that allows to run Box86/64 and Wine natively on Android. It was firstly used in **Pipetto-crypto**'s **Androbox** project. Some time later, the **Termux-box** developer, **olegos2**, created a glibc version of his project, named **Mobox**, and found the correct dynamic recompiler settings for some heavier games. The **BioShock dilogy**, on Mobox, and the **BRVM 2.6** release, based on it, became playable on midrange Snapdragon SoCs at **almost full speed**, using **DXVK prior to 0.96** for the first part running in **DirectX 10** mode, and **DXVK 1.10.3 or above** for the second part running in **DirectX 9** mode. In January 2024, the updated release, **BRVM 2.7**, ran **Grand Theft Auto IV** at slightly higher FPS than Winlator, but the game still needs the city to be empty for playable FPS.
### Games that run on old and ultrabudget devices
Unfortunately, the only Wine-based emulator that runs games on such devices, is ExaGear. Using the BRVM 2.0.5 release, **Shrek 2: The Game**, and a beta version of **Hard Truck 2: King of the Road** (**Hard Truck 2 v5.3** by **ValuSoft**), were run at 15 to 20 frames per second, with lowered graphics, on **Galaxy J7 2016**, with **Astrako**'s **Treble-based custom firmware**.

## Project Name and Logo
### Name Origin
The project name is based on the protagonist of one of the favorite fairy tales of the main developer's childhood, **The Sleeping Beauty in the Woods** (Charles Perrault, 1697). The version of that fairy tale by the Brothers Grimm (1812), is named **Dornröschen**, which means **Little Briar Rose**.
### Old Logo
![](https://github.com/Gamelover7825/BRVM/blob/main/resources/oldlogo_small.png)

The logo prior to version 2.0 features Sleeping Beauty from **Shrek the Third**, a **2007 DreamWorks animated film**, in **sepia** and **grayscale** effects.

### New Logo
![](https://user-images.githubusercontent.com/44730743/262770045-99e5da16-9d12-4d04-9473-4d3393e98482.gif)

The logo since version 2.0.5 features Sleeping Beauty from Shrek the Third, together with **Snow White, from the same film**, in original colors. It is set in the virtual machine as the default desktop wallpaper.