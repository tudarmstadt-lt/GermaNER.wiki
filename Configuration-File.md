The [configuration file](https://github.com/tudarmstadt-lt/GermaNER/blob/master/germanner/src/main/resources/config.properties) is used to configure different settings and feature options. 

Below are most important configuration elements.

1. mode=` t` OR `f `OR `ft`: Set the mode to t to tag texts either using the builtin GermaNER model or one from your file system. If this `t` is provided and the `modelDir` configuration element is empty, GermaNER will use the builtin model