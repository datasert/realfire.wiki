Overview
--
Realforce is a desktop application built on top of Java 8 and industry standard Eclipse RCP Platform. It is supported on Mac, Windows and Linux platforms.

It unifies all data interactions with Salesforce into a easy to use, performing and feature rich solution. It started in 2010 as "Realforce Explorer" and recently rebranded as "Datasert Realforce".

Features
--
Check out this [wiki](../Realforce-Features) for more details

System Requirements
--

The only system requirement is that Java 8 64 bit JDK is installed in your system. Note that 32bit JDK will not work. You can check if your system has 64 bit Java using following command.

```
$ java -d64 -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)
```
Notice the *Java HotSpot(TM) 64-Bit* part, which confirms it is 64bit. If you have 32 bit JDK, it will give following message.

```
$ java -d64 -version
This Java instance does not support a 64-bit JVM. Please install the desired version.
```
If you do have 32 bit JDK, install 64 version of Java as follows.

**Mac**: Best way to install java in Mac is via [Brew](https://brew.sh/). Check out [this help](https://stackoverflow.com/questions/24342886/how-to-install-java-8-on-mac) for instructions.

**Windows**: You will have to download from [Oracle Site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Make sure you select **Windows x64**. Check out [this help](https://blog.nem.io/how-to-install-java-8-64-bit-on-windows/) for instructions.

Download
--
Latest version of Realforce can be downloaded from following links. Mac and Linux versions are packaged as `.tar.gz` and windows version is packaged as `.zip`. Full download size is around `110MB`.

Windows [realforce-2.0.21-windows.x86_64.zip](https://d22f903b4ze18b.cloudfront.net/realforce/releases/2.0.21/realforce-2.0.21-windows.x86_64.zip)

Mac [realforce-2.0.21-mac.x86_64.tar.gz](https://d22f903b4ze18b.cloudfront.net/realforce/releases/2.0.21/realforce-2.0.21-mac.x86_64.tar.gz)

Linux
(due to build issue, Linux downloads are not available yet)!

Install
--
Realforce is a "Portable" application, which doesn't install files into protected places like `Program Files` or `/Applications` folders. It will run from the folder that you have extracted to.

Just extract the downloaded package into a folder where you want to keep the executables. However, here are some suggestions.

Windows: `C:\Users\{username}\Applications`

Mac/Linux: `~/Applications`

Launch
--
Launch the executable as outlined below to start the app.

Windows
```
Run realforce.exe from extracted folder
```

Mac
```
First time: Right click on Realforce.app from extracted folder and select Open.
Subsequently: Double click on Realforce.app from extracted folder.
```
Workspace
--
Realforce creates a workspace folder to store all configuration, data, cache etc., This folder is created at `~/.realforce` in all platforms.

Update
--
Realforce has update check built in. It usually check for newer versions automatically and prompt you to install latest version. If you would like to check manually, navigate to menu `Help -> Realforce -> Check for Updates` and it should inform on latest version availability.

Having trouble?
--
If you have any kind of issues (either System Setup, Product Installation or Product Usage), feel free to get in touch with us at <support@datasert.com> or by creating issue at <https://github.com/datasert/datasert-realforce/issues/new>.

Have Feature Request?
--
Do you have some feature in mind that would be helpful for others? Let us know, and we promise we will do our best to have it implemented. Create an issue with feature request at <https://github.com/datasert/datasert-realforce/issues/new>.
 