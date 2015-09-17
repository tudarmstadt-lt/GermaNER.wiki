GermaNER is easily customizable either for different languages or different application domains.

# GermaNER for different langauges
What makes GermaNER German specific is the resources used to generate different features. Some of the features such as TODO are solely used for German datasets. To adapt GermaNER for different languages:
* Download the source code from [GermaNER] 
* Replace the following datasets (in [data.zip](https://github.com/tudarmstadt-lt/GermaNER/blob/master/germaner/src/main/resources/data.zip)), with the same name and same data format
   * 200k_2d_wordlists: TODO .....
   * topicCluster.txt:
   * topicCluster50.txt:
   * topicCluster200.txt:
   * topicCluster500.txt:
   * uperCasetopicClaster.txt:
   * clark10m256
* Zip the new datasets as data.zip and re-compile the from source. See [here](https://github.com/tudarmstadt-lt/GermaNER/wiki/User-Guide) how to compile from source code.
# Extending GermaNER feature extractors