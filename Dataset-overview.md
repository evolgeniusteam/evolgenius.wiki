### A dataset typically consists of three sections
* annotation,
* modifiers and
* data

For example:
>  \## -- here is an example dataset of a barplot; lines start with # are annotations and will not be parsed by EvolView --   
>  \## -- the following are the modifiers --   
>  \## -- please use TAB to separate the modifiers and their values   
>  !legendText	group 1,group 2,group 3   
>  !legendTitle	Example of barplots   
>  !legendStyle	circle   
>  !colors	#028482,#7ABA7A,#B76EB8   
>  !plotwidth	200   
>  \## -- annotation can be also put here --   
>  \## -- here comes the data --   
>  \## -- please use TAB to separate the columns --   
>  A	8,13,5   
>  B	10,20,7   
>  C	8,9,7   
>  D	20,5,20    
            
![](https://lh3.googleusercontent.com/-cS2wPz9BY9Q/UahvZekRKWI/AAAAAAAAAOI/AFtxkQZqzoE/w547-h249-no/skitch2.png)

### Annotations
Lines with the first character as '#' are annotations. Annotations are usually at the beginning of a dataset; however if desired, annotation lines can be placed anywhere in a dataset.

### Modifiers / Key-Attribute pairs
KA - pairs usually start with '!', and are separated by a single 'tab' character; KA pairs are used to specify or change certain default settings / behavior of a dataset, for example:

* to set the title or legend
* to change the width, height or opacity of the dataset

in some cases, the attribute part of a KA-pair is optional.

Here are a list of KA-pairs common to all datasets; dataset-specific KA-pairs will be introduced later.


