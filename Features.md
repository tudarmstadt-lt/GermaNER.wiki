The creation and selection of features is a crucial part in the development of NER systems. The creation
of all included features will be presented in feature groups, as the discussion, containing more specific information on the single features, if these can be switched off independently. 
The description on how to switch on and off single features can be found in [User Guide](https://github.com/tudarmstadt-lt/GermaNER/wiki/User-Guide).
//TODO: Example for every feature

## Character and Word Features
This feature group consists of the first and last character uni-, bi- and trigrams of the current token,
i.e.. prefixes and suffixes, time-shifted from -2 to +2. 

Similarly, character category pattern features, which are extracted from the current token based on unicode categories from clearTK are used, and were found to be an influential feature for the system. 

Further, we use the words themselves as features in a window between -2 and 2

## NE Gazetteers
This gazetteer feature was created through the assembling of several lists containing NEs. Gazetteers may help to identify NEs that are known to be proper nouns in other contexts. 

For the FreebaseList, several Freebase lists containing proper nouns were merged. Freebase (Bollacker et al., 2008) is an English community-curated data-base containing well-known places, people and things under CC-BY-license. It contains 47 million lists. The largest task relevant lists as well as lists with frequent NEs such as Country or Currency were chosen for the final list. Please consult the paper for details of the incorporated lists, the preparation of the chosen content and the formatting of the list.

Several other gazetteers were incorporated as features, such as personal name lists extracted with the NameRec tool from ASV Toolbox (Biemann et al., 2008) from large, publicly available corpora. 