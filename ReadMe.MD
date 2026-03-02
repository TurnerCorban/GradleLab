# Software Design Construction Lab 1: Maven

Dependencies:
* Gradle 8.8+ installed and in PATH
* Java 21 & 22 installed

## Quick commands for Maven functions:

### **Compile and package jar**



```shell
# Gradle installed locally
Gradle clean build
```
```shell
# Gradle wrapper
./Gradlew clean build
````

### **Execute program**
```shell
# Gradle installed locally
Gradle run
```
```shell
# Gradle wrapper
./Gradlew run
```

### **Run jar package**
```shell 
java -jar build/libs/GradleLab-1.0-SNAPSHOT.jar
```


## Lab Document: ##

| High Level Purpose Statement: | I want to learn how to use Gradle to bundle an existing Java project and deploy it, along with managing dependencies.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|:------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Experimental Design           | For this lab I will use Lab3/Lab4 from OOP due to it requiring an external dependency and containing many classes. I have used Gradle briefly for another class, but I will need to learn how to package a program with it from scratch, along with how it differs from Maven.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Resources Available           | Gradle has excellent documentation that includes tutorials. Any other help I need can come from stackoverflow or similar forums.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Time Estimate:                | I believe this project will take about 6 hours. From my experience with the previous Maven lab, I know that                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Experiment Notes:             | I ran into some unexpected issues with how Gradle interacts with IntelliJ. The features I used in my project require Java 22, and even though the Gradle Wrapper included (8.8) should theoretically support 22, the program would not run or compile. I even had the same issue after installing Gradle 9.3.1 (latest) locally. I fixed it by first creating the project using Java 22, then configuring Gradle to use JVM 21. The features I needed were available under --enable-preview, so I was able to run/build the project with Java 21. I finally configured Gradle to package the Jar with Java 22. Other than the version problems, Gradle was easy to use, and subjectively easier to understand than Maven. It includes an init command to set up Gradle, even in an existing directory, and a wrapper that doesn't require other users to install Gradle. Additionally, Kotlin was much easier to understand and configure than the CSV that Maven uses. | 
| Results:                      | I successfully converted the existing Data Viewer program to use Gradle. Gradle can package a JAR that includes the Java classes, dependencies, and the data CSV file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Consequences for the Future:  | Like Maven, Gradle is a modern package manager widely used for application testing and deployment. Although Maven is more established, Gradle is gaining support due to its highly extensible structure. Google uses Gradle to package applications in the Android SDK, meaning any Android app developed uses Gradle for package management.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |



