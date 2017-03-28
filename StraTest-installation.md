# Installation steps

You can choose to download the source code or to directly use the runnable jar with a terminal.

## Compiling the source code on Linux

1. _Install git_
2. _Install ant_
3. _Install JDK 1.8_
3. Clone the StraTest git repository by issuing the following command in a terminal:

`git clone https://github.com/stratosphr/_StraTest_.git`

4. Enter the StraTest root directory by issuing the following command in a terminal:

`cd _StraTest_`

5. All JAVA source files can be found in the `src` folder
6. The source code can be compiled by issuing the following command in a terminal:

`ant -propertyfile stratest.properties -buildfile stratest.xml`

7. The previous command created a StraTest.jar file .

## Running the binary version on Linux

1. _Install JDK 1.8_.
2.  Download the StraTest jar file by clicking this [link](https://github.com/stratosphr/_StraTest_/raw/master/StraTest.jar).
3. Download EBM examples by clicking this [link](https://github.com/stratosphr/_StraTest_/raw/master/examples.zip).
4. Extract the downloaded examples by issuing the following command in a terminal:

`unzip examples.zip`

5. After the extraction, the examples can be found in `resources/eventb`.

6. Run the StraTest jar file by issuing the following command in a terminal:

```
java -jar StraTest.jar resources/eventb/threeBatteries/threeBatteries.ebm resources/eventb/threeBatteries/threeBatteries_default.ap
```

7. The computed graphs, tests, and statistics are all generated in the `resources/eventb/threeBatteries/outputs` folder.