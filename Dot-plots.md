_**NOTE**_    
_please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._

Dot plot is a variant of Bar chart, therefore a dataset for Bar charts can be used directly.

First, let's see some examples:

Let's start with a simple tree:

> (A:0.1,(B:0.2,(C:0.3,D:0.4)100:0.05)100:0.1)90:0.43; 

... and an example dataset:

> \##dot plots   
>  !groups	dot 1,dot 2,dot 3   
>  !colors	#028482,#7ABA7A,yellow   
>  !title	Example of dot plot   
>  \# -- legends --   
>  !legendstyle	circle   
>  !showLegends	1   
>  \## -- if !scalebycol is set to 1, each column of data will be scaled independently   
>  !scalebycol	0   
>  !byarea	1   
>  \# ---- grid and grid label / group label are also supported --   
>  !grid	1    
>  !gridlabel	1   
>  \# stroke and stroke color also work here    
>  !defaultStrokeColor	pink   
>  \#!defaultStrokeWidth	2    
>  \# here shape can be 'rect' or 'circle'; roundedcorner only applies to 'rect' shapes ...    
>  !dotplots	shape=circle,margin=2,colwidth=30,roundedcorner=3    
>  \## -- show data value works at here as well --    
>  !showdataValue	show=1,fontsize=12,fontitalic=0,fontcolor=black    
>  A	8,13,5    
>  B	10,20,20    
>  C	8,9,7    
>  D	20,20,20    

here is how the plot looks like:

![](https://www.evernote.com/shard/s130/sh/2243ad16-1f95-45ef-b35e-7cbf7e7e466f/bff76fb9b9eff51464723c49a8223b9e/res/af4566e9-4925-4037-ba7e-2bd9ec128f98/skitch.png)

By default, data are represented by dots / filled circles; however they could be alternatively represented by rectangular:

![](https://www.evernote.com/shard/s130/sh/275854cf-6f98-41f1-8e87-b323bce98fc6/d252b32889ab7627a9286c7f07015d2a/res/790adf2a-41e3-40c2-8c3a-f0884dd0f598/skitch.png)

Here is the dataset:

> \##dot plots    
>  !groups	dot 1,dot 2,dot 3    
>  !colors	#028482,#7ABA7A,yellow    
>  !title	Example of dot plot    
>  !legendstyle	rect    
>  !showLegends	1    
>  !byarea	1    
>  !grid	1   
>  !gridlabel	1    
>  !defaultStrokeColor	pink    
>  \#!defaultStrokeWidth	2    
>  !dotplots	shape=rect,margin=2,colwidth=30,roundedcorner=3    
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start,fontcolor=black    
>  A	8,13,5     
>  B	10,20,20    
>  C	8,9,7    
>  D	20,20,20A	8,13,5    
>  B	10,20,20    
>  C	8,9,7    
>  D	20,20,20     

## supported 'modifiers'

The following 'modifiers' (Key-Value pairs) are supported for bar charts:

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated text</td><td style="border: 1px solid #ccc; padding: 5px;"> Legend texts; for example 'group_a,group_b,group_c'</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;"> rect or circle or star </td><td style="border: 1px solid #ccc; padding: 5px;"> shapes to be plotted before the legend texts; default = rect </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated color codes or names</td><td style="border: 1px solid #ccc; padding: 5px;"> colors to be applied to the shapes specified by LegendStyle; for example 'red,green,yellow' ; note the number of colors should match the number of legend fields</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>modifiers shared with Bar Charts</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> modifiers that apply to both Bar Charts and Dot Plots </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>grid </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> show a background grid </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>gridlabel or <tt>!</tt>axis </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> show grid labels (note: does not work in circular modes </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>defaultStrokeWidth </td><td style="border: 1px solid #ccc; padding: 5px;"> any value &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> stroke width that applies to both legends and the chart </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>defaultStrokeColor </td><td style="border: 1px solid #ccc; padding: 5px;"> any valid color name such as red and yellow and html hex color such as #FF00FF </td><td style="border: 1px solid #ccc; padding: 5px;"> stroke color that applies to both legends and the chart; see more about stroke colors; also see the section bellow </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>dot plots specific</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>scalebycol  </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> scale the data by column, i.e. the max value in a column will take the maximum plot width of a column; default is to scale by the maximum of all data  </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>dotplots </td><td style="border: 1px solid #ccc; padding: 5px;"> see section the !dotplots modifier</td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong> show data values</strong></i> </td><td style="border: 1px solid #ccc; padding: 5px;">  see section show data value for more details  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                    </tbody>
                </table>

_**notes on preparing your datasets!!**_

1. please always use TAB to separate the modifiers and their values.
1. if a modifier is used (accidentally) multiple tiles, only the last one will be used.
1. the "data" part of this dataset can only contain two columns of tab-delimited texts; the third column, if presents, will be ignored
1. please also always use TAB to separate the columns in the data section.

## Strokes

User can choose different stroke colors for different columns using the modifier !colors; for example, by simply changing the value of !colors to :

> \#028482:blue,#7ABA7A:gold,#B76EB8:darkgrey

we can have a dot plot like the following:

![](https://www.evernote.com/shard/s130/sh/d01ab0f3-b213-46bc-87c5-3817a58d9157/9d5926e91e93e02a286517a94c4ed19b/res/29648713-6be9-48f1-9850-74af999c1aa3/skitch.png)

Here is the complete version of the dataset:

> \##dot plots    
>  !groups	dot 1,dot 2,dot 3    
>  \## -- set stroke color --    
>  !colors	#028482:blue,#7ABA7A:gold,#B76EB8:darkgrey    
>  \## -- set stroke width to 2 --    
>  \#!defaultStrokeColor	pink    
>  !defaultStrokeWidth	2    
>  !title	Example of dot plot    
>  !legendstyle	circle    
>  !showLegends	1    
>  !byarea	1    
>  !grid	1    
>  !gridlabel	1    
>  !dotplots	shape=circle,margin=2,colwidth=30,roundedcorner=3    
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start,fontcolor=white    
>  A	8,13,5    
>  B	10,20,20    
>  C	8,9,7    
>  D	20,20,20       

Please see more about stroke color and width.

## the !dotplots modifier

The 'value' of the 'key' _**!dotplots**_ can be any combination of the following, separated by a ",":

_shape=circle,margin=2,colwidth=30,roundedcorner=3_

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>alternative value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> shape = circle </td><td style="border: 1px solid #ccc; padding: 5px;"> rect </td><td style="border: 1px solid #ccc; padding: 5px;"> shape of the dot plots; default is circle </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> colwidth=30 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set pixel width per column ; optional; default = 20 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> margin=2 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set pixel space between columns; optional; default = 0 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> roundedcorner=1 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set rounded corner in pixels for rectangular; valid when shape=rect; optional, default = 0 </td></tr> 
                    </tbody>
                </table>

## show data value

The 'value' of the 'key' _**!showdataValue**_ can be any combination of the following, separated by a ",":

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>alternative value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> show = 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> show or hide data values; optional; the data values will be shown if omitted </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontsize=12 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer </td><td style="border: 1px solid #ccc; padding: 5px;"> set font size; optional; default = 10 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontcolor=red </td><td style="border: 1px solid #ccc; padding: 5px;"> any value color name </td><td style="border: 1px solid #ccc; padding: 5px;"> set text color; optional; default = 'black' or 'white' depending on the background color </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontitalic=1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set font italic; optional; default = 0 </td></tr> 
                    </tbody>
                </table>

_**NOTE**: when 'fontcolor' is omitted, the default font color will be either 'black' or 'white' depending the background color, for example:_

![](https://www.evernote.com/shard/s130/sh/a412ebd5-bc74-4c8c-abd2-7278a55e74be/6f0beba8e9886e630587466973888e15/res/7ec877c4-6f3d-4734-8e0a-ec5ae5ad215c/skitch.png)

The purpose here is to ensure the readability of the texts on any background colors.

Here is the dataset:

> !groups	dot 1,dot 2,dot 3    
>  !colors	#028482,#7ABA7A,yellow    
>  !title	Example of dot plot    
>  !legendstyle	circle     
>  !showLegends	1     
>  !byarea	1     
>  !grid	1     
>  !gridlabel	1    
>  !defaultStrokeColor	pink    
>  !dotplots	shape=circle,margin=2,colwidth=30,roundedcorner=3    
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start    
>  A	8,13,5    
>  B	10,20,20    
>  C	8,9,7   
>  D	20,20,20       

In this particular case, if we force the text color to 'white':

> !groups	dot 1,dot 2,dot 3    
>  !colors	#028482,#7ABA7A,yellow    
>  !title	Example of dot plot    
>  !legendstyle	circle    
>  !showLegends	1    
>  !byarea	1    
>  !grid	1      
>  !gridlabel	1    
>  !defaultStrokeColor	pink    
>  !dotplots	shape=circle,margin=2,colwidth=30,roundedcorner=3    
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start,fontcolor=white    
>  A	8,13,5    
>  B	10,20,20    
>  C	8,9,7      
>  D	20,20,20    

... the texts of the 3rd column where the background color is yellow are unreadable:

![](https://www.evernote.com/shard/s130/sh/5e8620f3-0619-40ff-9e14-e88492618f47/6544af9dd5045bf169748a251be24624/res/d5cf14a6-510b-48e7-91e3-de01c586cd31/skitch.png)

