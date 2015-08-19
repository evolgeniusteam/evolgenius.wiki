### pie charts overview

NOTE

please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary.




Pies will be displayed on internal and leaf branches. Here is an example:

![](https://lh4.googleusercontent.com/-9gYQorfNJco/UZu22IdksQI/AAAAAAAAAA4/XBeuhIkPEIw/w816-h413-no/skitch.png)

User can upload multiple pie-chart datasets to a tree, but only one can be displayed at a time. However user can control which one should be displayed using the control panel:

![](https://lh6.googleusercontent.com/-w-MAXv4QtqE/UZu4rmH82yI/AAAAAAAAAB8/OFSbjW6nslI/w248-h102-no/skitch.png)

### supported modifiers

Supported Key-Value pairs for pie charts:

<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated text</td><td style="border: 1px solid #ccc; padding: 5px;"> Legend texts; for example 'group_a,group_b,group_c'</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;"> rect or circle or star </td><td style="border: 1px solid #ccc; padding: 5px;"> shapes to be plotted before the legend texts; default = rect </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated color codes or names</td><td style="border: 1px solid #ccc; padding: 5px;"> colors to be applied to the shapes specified by LegendStyle; for example 'red,green,yellow' ; note the number of colors should match the number of legend fields</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>pie charts specific</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>minradius </td><td style="border: 1px solid #ccc; padding: 5px;"> any float number &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> minimal pixel radius of the pies </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>maxradius </td><td style="border: 1px solid #ccc; padding: 5px;"> any float number &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> maximal pixel radius of the pies </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>area </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> use user inputs as the areas of the pie charts </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>radius </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> use user inputs as the radiuses of the pie charts </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>new: show data values</strong></i> </td><td style="border: 1px solid #ccc; padding: 5px;">  see section <a href="/p/evolgenius/wiki/EvolViewDatasetPieCharts#show_data_value">show data value</a> for more details  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> </tbody></table>

### notes on preparing your dataset!!

1. please always use TAB to separate the modifiers and their values.
1. some modifiers should not be used in combination, e.g. !area and !radius are mutually exclusive. However if both are used (accidentally), only the last one will be used.
1. if a modifier is used (accidentally) multiple tiles, only the last one will be used.
1. the "data" part of this dataset can only contain two columns of tab-delimited texts; the third column, if presents, will be ignored

## some examples

The following we will provide you some examples. You can copy & paste the tree and datasets to EvolView to reproduce the results.

### the yeast duplication tree

**the tree (in Newick format)**

> ((((((((((Saccharomyces_cerevisiae:0.054377,Saccharomyces_paradoxus:0.039196)Saccharomyces_subclade:0.035915,Saccharomyces_mikatae:0.082075)Saccharomyces_subclade:0.054132,Saccharomyces_bayanus:0.128022)Saccharomyces:0.485857,Candida_glabrata:0.874698)Saccharomycetaceae_subclade:0.060179,Naumovia_castellii:0.761269)Saccharomycetaceae_subclade:0.182516,(Lachancea_waltii:0.700985,(Kluyveromyces_lactis:0.770604,Agossypii:0.758273)Kluyveromyces:0.118441)Saccharomycetaceae_subclade:0.146942)Saccharomycetaceae:1.069627,(Debaryomyces_hansenii:0.591048,Candida_albicans:0.851762)Saccharomycetales_subclade:0.866539)Saccharomycetales_subclade:0.844816,Yarrowia_lipolytica:1.745091)Saccharomycetales:0.650477,(Emericella_nidulans:0.618015,(Magnaporthe_grisea:0.446021,(Neurospora_crassa:0.412753,Gibberella_zeae:0.414866)Sordariomycetes_subclade:0.071418)Sordariomycetes:0.318914)Pezizomycotina:0.873484)Ascomycota_subclade:0.955079,Schizosaccharomyces_pombe:0.952249);

**dataset 1: "Duplication"**

>  \## for evolview; Yeast   
>  !Groups	WGD,SSD   
>  !colors	#9F0251,#4D8963   
>  !legendstyle	circle   
>  !title	Duplication mechanism   
>  !opacity	0.8   
>  Saccharomyces_cerevisiae,Saccharomyces_paradoxus	0,19   
>  Saccharomyces_cerevisiae,Saccharomyces_mikatae	0,20   
>  Saccharomyces_cerevisiae,Saccharomyces_bayanus	0,18   
>  Saccharomyces_cerevisiae,Candida_glabrata	0,22   
>  Saccharomyces_cerevisiae,Naumovia_castellii	862,0   
>  Saccharomyces_cerevisiae,Lachancea_waltii	0,29   
>  Saccharomyces_cerevisiae,Candida_albicans	0,53   
>  Saccharomyces_cerevisiae,Yarrowia_lipolytica	0,26   
>  Saccharomyces_cerevisiae,Neurospora_crassa	0,169   

_**important:**_

1. an internal branch / node is identified by the names of two leaf nodes; the former is the last common ancestor of the latter
1. the values of an internal branches are separated by ",", e.g. 0,19
1. the number of values of all internal nodes should be the same (two in this dataset)
1. the same number of colors should be provided by "!colors" ("#9F0251,#4D8963" in this case)
1. and the same number of "groups" should also provided by "!groups"

![](https://lh4.googleusercontent.com/-R-u24Mha6MI/UZu5CUHiHNI/AAAAAAAAACg/GWGO3uk7RZc/w579-h405-no/pie1.png)

**dataset 2: overlap with other duplicates**

> \# for evolview; Yeast   
>  \## created at may 25, 2011   
>  !Groups	WGD-O,WGD-N,SSD-O,SSD-N   
>  !colors	#9F0251,#f88ef9,#effc00,#4D8963   
>  !legendstyle	circle   
>  !title	overlap with other duplicates   
>  !opacity	0.8   
>  Saccharomyces_cerevisiae,Saccharomyces_paradoxus	0,0,24,14   
>  Saccharomyces_cerevisiae,Saccharomyces_mikatae	0,0,14,11   
>  Saccharomyces_cerevisiae,Saccharomyces_bayanus	0,0,13,16   
>  Saccharomyces_cerevisiae,Candida_glabrata	0,0,4,18   
>  Saccharomyces_cerevisiae,Naumovia_castellii	77,792,0,0   
>  Saccharomyces_cerevisiae,Lachancea_waltii	0,0,12,28   
>  Saccharomyces_cerevisiae,Candida_albicans	0,0,18,42   
>  Saccharomyces_cerevisiae,Yarrowia_lipolytica	0,0,11,16   
>  Saccharomyces_cerevisiae,Neurospora_crassa	0,0,28,143   

![](https://lh6.googleusercontent.com/-7xv0iAH4ZUQ/UZu5OpuSjjI/AAAAAAAAADE/Dwz_Q-Cf1Bs/w585-h397-no/pie2.png)

### show data value

First, let's see an example using the same tree as above:

> \## for evolview; Yeast   
>  \## by weihua chen; use Nature data   
>  \## created at may 25, 2011   
>  !Groups	WGD-O,WGD-N,SSD-O,SSD_N   
>  !colors	#9F0251,#f88ef9,#effc00,#4D8963   
>  !legendstyle	rect   
>  !title	overlap with WGDs   
>  !opacity	0.8   
>  !showlegends	0   
>  !showDataValue	show=1,fontsize=12,fontcolor=darkblue,titalic=1   
>  Saccharomyces_cerevisiae,Saccharomyces_paradoxus	0,0,11,27   
>  Saccharomyces_cerevisiae,Saccharomyces_mikatae	0,0,0,25   
>  Saccharomyces_cerevisiae,Saccharomyces_bayanus	0,0,4,25   
>  Saccharomyces_cerevisiae,Candida_glabrata	0,0,2,20   
>  Saccharomyces_cerevisiae,Naumovia_castellii	869,0,0,0   
>  Saccharomyces_cerevisiae,Lachancea_waltii	0,0,0,40   
>  Saccharomyces_cerevisiae,Candida_albicans	0,0,9,51   
>  Saccharomyces_cerevisiae,Yarrowia_lipolytica	0,0,7,20   
>  Saccharomyces_cerevisiae,Neurospora_crassa	0,0,20,151   

![](https://lh4.googleusercontent.com/-ff51XU2Ttjw/VChwjWl5LAI/AAAAAAAAAXE/9nG_qbjTyec/w779-h443-no/EvolView__project_-_DEMOS__tree_-_yeast_duplications.png)

The 'value' of the 'key' _**!showdataValue**_ can be any combination of the following, separated by a ",":

<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>alternative value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> show = 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> show or hide data values; optional; the data values will be shown if omitted </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontsize=12 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer </td><td style="border: 1px solid #ccc; padding: 5px;"> set font size; optional; default = 10 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontcolor=red </td><td style="border: 1px solid #ccc; padding: 5px;"> any value color name </td><td style="border: 1px solid #ccc; padding: 5px;"> set text color; optional; default = black </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontitalic=1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set font italic; optional; default = 0 </td></tr> </tbody>
                </table>

more examples to be added...

