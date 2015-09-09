How to run GermaNER:

* From Commandline

    * Download the jar file from [here](https://github.com/tudarmstadt-lt/GermaNER/releases/download/germaNER0.9.1/GermaNER-09-09-2015.jar)
    * Download the configuration file from [here](https://github.com/tudarmstadt-lt/GermaNER/blob/master/germanner/src/main/resources/config.properties)
    * To train a model, run it as follows
       1. `java -jar -t TESTFILE` OR
       1. `java -jar -t TESTFILE -o OUTPUTFILE` OR
       1. `java -jar -t TESTFILE -o OUTPUTFILE -c CONFIGFILE` OR
       1. `java -jar -i TRAINFILE `OR
       1. `java -jar -i TRAINFILE -t TESTFILE` OR
       1. `java -jar -i TRAINFILE -t TESTFILE -o OUTPUTFILE -c CONFIGFILE`

Where `-t TESTFILE` is the document to be tagged,` -i TRAINFILE ` is the tarining data, as explainde [here] (https://github.com/tudarmstadt-lt/GermaNER/wiki/File-Format), `-o OUTPUTFILE` is the tagged output file, and `-c CONFIGFILE` is the configuration file as explained [here](https://github.com/tudarmstadt-lt/GermaNER/wiki/Configuration-File) and 
    * To tag your document, the document format should be as it is explained here, run it as follows
* Inside an application

  TODO

* From source

    * Get the source code from here
    * Compile GermaNER using the following command