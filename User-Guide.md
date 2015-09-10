How to run GermaNER:

* From Commandline

    * Download the jar file from [here](https://github.com/tudarmstadt-lt/GermaNER/releases/download/germaNER0.9.1/GermaNER-09-09-2015.jar)
    * Download the configuration file from [here](https://github.com/tudarmstadt-lt/GermaNER/releases/download/germaNER0.9.1/config.properties)
    * Download a test file [here](https://github.com/tudarmstadt-lt/GermaNER/releases/download/germaNER0.9.1/test_de.tsv)
    * Download a training file [here](https://github.com/tudarmstadt-lt/GermaNER/releases/download/germaNER0.9.1/full_train.tsv)
    * To test a file that was trained on our model, run as follows:
        * `java -jar GermaNER-09-09-2015.jar -t TESTFILE -o OUTPUTFILE -c CONFIGFILE -d OUTPUTFOLDER`
        + where `-o OUTFILE` (name of the outputfile), `-c CONFIGFILE` (name of the configuration file), and `-d OUTPUTFOLDER` (name of the output directory) are optional parameters. 
However, if you want to test one of your own models, take care that you use the same configuration file as in the training.
    * To train (and optionally test) a model, run it as follows
       * `java -jar GermaNER-09-09-2015.jar -f TRAINFILE -t TESTFILE -o OUTPUTFILE -c CONFIGFILE`

       * Where `-t TESTFILE`, `-o OUTPUTFILE`, and `-c CONFIGFILE` are optional parameters.  `-t TESTFILE` is the document to be tagged,` -f TRAINFILE ` is the training data, as explained [here] (https://github.com/tudarmstadt-lt/GermaNER/wiki/File-Format), `-o OUTPUTFILE` is the tagged output file, and `-c CONFIGFILE` is the configuration file as explained [here](https://github.com/tudarmstadt-lt/GermaNER/wiki/Configuration-File) and 
    * To tag your document, the document format should be as it is explained here, run it as follows
* Inside an application

  TODO

* From source

    * Get the source code from here
    * Compile GermaNER using the following command