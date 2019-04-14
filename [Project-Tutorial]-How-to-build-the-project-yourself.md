# How to build project yourself

This a free and open source software; This GitHub. You can download, make changes, build project yourself and either use privately or publish to public. You're free.

## Requirements

- First, install the JDK 8 from the <a href="https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html">official Oracle site</a>.  
- Second, install the latest git version from the <a href="https://git-scm.com/downloads">official Git site</a>.  
- Third, install the latest maven 3 from the <a href="https://maven.apache.org/download.cgi
">official Apache Maven site</a>.

Maven does not have installer for Windows. Download the binary zip archive and extract it to C:/Program Files/apache-maven-VERSION folder. The VERSION should be like 3.6.0 or 3.6.1 etc.  

After extraction, set up environment variables. Refer to <a href="https://www.mkyong.com/maven/how-to-install-maven-in-windows/">this article</a> for how to setup the environment variables for the apache maven.

**Make sure to set up the environment variables correctly by entering "mvn -version" (without quotes) to command prompt. If it gives an error like "... is not recognized as an internal or external command, operable program or batch file" you are not correctly setup maven.**

## Cloning the project

First, select a directory that project contain. Do not create a special folder for the project; it already creates a folder named "LifeSkript", so you can even use the desktop.

Second, Right click to air in selected folder (or desktop) and select "Git Bash Here" or open an elevated command prompt.

Third, enter the command "git clone https://github.com/LifeMC/LifeSkript.git" and wait it to complete. After it's complete, close the command prompt.

## Making changes and building the project

If you don't plan to make your local changes or using a unreleased nightly build from recent commits; we recommend you to download a pre-built JAR file from the <a href="https://github.com/LifeMC/LifeSkript/releases">releases page</a>.

If you are sure; then just make your local changes or if you just want to build project yourself (e.g: for building - and using - a unreleased nightly build from recent commits) then continue to next step without changing anything.

For building the project and get the final JAR file, you can run the build project shortcut on the LifeSkript project root folder. Click two times to file for starting the build. If you setup the maven correctly, the build will start. Unless some of the repositories are down or the project is heavily abandoned, the build will complete successfully after a short period of time.

After the completion of build, the command prompt should be automatically close, if it's don't closed, then press enter. After the completion of build, just open the target folder in the LifeSkript project root folder. It should contain three files:

- Skript-original.jar
- Skript.jar
- LifeSkript-VERSION-shaded.jar

Use the last shaded one. First one is the just Skript without any dependency and it's unsupported. The two others are just same. We recommend the shaded one. Copy the your prefence of JAR file to your servers plugins directory and you should be fine.

## If you are failing in some step

If you're failing (e.g getting errors) with exactly following this tutorial, then this tutorial is probably outdated or you're just downloaded wrong versions, setup the maven incorrectly, or the repositories are down.

If you're reading this from the future, or just failing many times trying to build project yourself via exactly following this tutorial:

- First, check the status of the project. I might decided to abandon or not continue to this project or simply i don't have time for it.

- Second, search the error you get in the Google. Since we're using popular libraries, it should be others having your problem.

- Third, unless you are stick to old versions like 1.7 or 1.8, decide to use another Skript fork, like <a href="https://github.com/SkriptLang/Skript">bensku's fork</a>.