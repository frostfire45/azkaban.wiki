# Azkaban Services

## Getting Started
### Pre-Req
1. Install Java JDK, either by package manager or from [Oracle](https://www.oracle.com/technetwork/java/javase/downloads/index.html) <br>
    1. CentOS / Fedora <br>  `dnf install java-1.8.0-openjdk`
    1. Debian / Ubuntu <br>  `apt-get install jdk-8-jdk`
<br> <br>


2. Export java home. This is required when you  run the gradlew command. If this is not set within your profile you will receive errors when executing the build. <br> 
    1. CentOS / Fedora <br>  `export JAVA_HOME=/usr/java/<jdk version>` you can use the TAB button to auto select
    2. Debian / Ubuntu <br>  `export JAVA_HOME=/usr/lib/jvm/<jdk version>` you can use the TAB button to auto select

***
## Installing 
1. Clone Azkaban `git clone https://github.com/frostfire45/azkaban.git`
2. `cd azkaban`
3. To test if all is working well
    * `./gradlew`
    * If all works well, it should say **Build Complete**
4. Run `./gradlew build`
    * This will build each individual modules that are within the Azkaban folder. 
    * Other commands for the gradlew are included below. 
        * `./gradlew clean #Removes previous build commands.`
        * `./gradlew installDist  #Move builds to directory of choice`
        * `./gradlew test #Test` 
        * `./gradlew build -x test #build without Test` 
5. Install a fully built module into a directory of choice
    * `./gradlew installDist /my/azkaban/directory/ ` Not Reliable 
    * OR
    * Change to directory of module you want installed
        * `tar -xvf <module>/build/distribution/<module>.tar.gz --directory {/target/directory}`
        * `unzip <module>/build/distribution/<module> -d {/path/to/extract}`
# Build and install distributions


# Run tests
./gradlew test

# Build without running tests
./gradlew build -x test
```
