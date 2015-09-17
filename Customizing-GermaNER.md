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
* Zip the new datasets as data.zip and compile it from source. See [here](https://github.com/tudarmstadt-lt/GermaNER/wiki/User-Guide) how to compile from source code.

# Extending GermaNER feature extractors
Extending the existing feature extractors requires changing the source code in a couple of places and re-compiling GermaNER.
Below we will explain how to extend feature extractors for GermaNER. we will have two kinds of feature extractor extensions. The first type is where we like to include a binary feature extractor which checks existence of a word in a list. An example is if a token is a first name, last name, organization name, and so on. 

The second type of feature exctractor is a feature lookup extension. This type of feature extractor require a `<key,value>` pair, where the extractor looks for a `value` for a given `key`. The key is a single word and the value can be anything such as POS tag, lemma, stemm, topic clastur lable, and so on.

### Binary/Existence feature extractor extension template

### Lookup/`<key,value>` feature extractor extension template