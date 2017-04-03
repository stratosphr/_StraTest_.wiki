# **StraTest Installation Procedure**

***

## 1. Linux Systems
### Using Executable JAR File
1. Download and install JAVA SE Development Kit 1.8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
2. Download the StraTest zip file from [here](https://github.com/stratosphr/_StraTest_/raw/master/stratest.zip) and extract it by issuing the following command in a terminal:
`unzip stratest.zip`
3. The extraction created a StraTest_jar folder containing the `lib` and `resources` folders as well as the executable JAR `StraTest.jar`.
4. StraTest requires two arguments to work: the path to the event-B model and the path to the abstraction predicates file. Examples of `.ebm` files (for the event-B model) and `.ap` files can be found in the `resources` folder.
5. Run StraTest by issuing the following commands in a terminal:
```
cd StraTest_jar
java -jar StraTest.jar resources/eventb/threeBatteries/threeBatteries.ebm resources/eventb/threeBatteries/threeBatteries_default.ap
```
### Using Source Files
1. Download and install GIT by following the steps described [here](https://git-scm.com/book/fr/v1/D%C3%A9marrage-rapide-Installation-de-Git).
2. Download and install ANT by following the steps described [here](http://ant.apache.org/manual/install.html#getBinary).
3. Clone the GIT repository for the StraTest source code by issuing the following command in a terminal:

`git clone https://github.com/stratosphr/_StraTest_.git`

4. All JAVA files constituting the source code can be found in the `src` folder.
5. Compile the StraTest source code by issuing the following commands in the terminal:
```
cd _StraTest_
ant -buildfile stratest.xml -propertyfile stratest.properties
```
6. StraTest requires two arguments to work: the path to the event-B model and the path to the abstraction predicates file. Examples of `.ebm` files (for the event-B model) and `.ap` files can be found in the `resources` folder.
7. Run the StraTest JAR file by issuing the following command in the terminal:
```
java -jar StraTest.jar resources/eventb/threeBatteries/threeBatteries.ebm resources/eventb/threeBatteries/threeBatteries_default.ap
```

***

## 2. Windows Systems
### Using Executable JAR File
1. Download and install JAVA SE Development Kit 1.8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
2. Download the StraTest zip file from [here](https://github.com/stratosphr/_StraTest_/raw/master/stratest.zip) and extract it.
3. The extraction created a StraTest_jar folder containing the `lib` and `resources` folders as well as the executable JAR `StraTest.jar`.
4. StraTest requires two arguments to work: the path to the event-B model and the path to the abstraction predicates file. Examples of `.ebm` files (for the event-B model) and `.ap` files can be found in the `resources` folder.
5. Run StraTest by issuing the following command in a terminal (using `cmd`):
```
cd StraTest_jar
java -jar StraTest.jar resources/eventb/threeBatteries/threeBatteries.ebm resources/eventb/threeBatteries/threeBatteries_default.ap
```
### Using Source Files

_Coming soon._