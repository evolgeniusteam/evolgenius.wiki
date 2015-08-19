_**NOTE**_    
_1. please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._
_1. please consult the tree 'heatmaps' in the DEMOS project to see the Heatmap in action_
_1. when exported to pdf using Firefox, the color gradient in the legend is known to be wrong; therefore Google Chrome is strongly recommended._

First, let's see some examples:

Let's start with a simple tree:

> (A:0.1,(B:0.2,(C:0.3,D:0.4)100:0.05)100:0.1)90:0.43; 

... and an example dataset:

> \#heatmap    
>  !legendTitle	Example of heatmap    
>  !showLegends	1    
>  \#!defaultStrokeColor	pink    
>  \#!defaultStrokeWidth	2    
>  !colorgradient	blue, yellow,red    
>  !colorgradientMarkLabel	0,5,10,15,20,25    
>  \# -- heatmap column labels --    
>  !showHeatMapColumnLabel	1    
>  !heatmapColumnLabels	e1,e2,e3,control    
>  \# -- heatmap --    
>  !heatmap	margin=2,colwidth=30,roundedcorner=2    
>  \# -- show data value     
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start    
>  A	-2,3,5,0    
>  B	7,9,10,23    
>  C	13,15,19,8    
>  D	20,22,25,4    

here is how the plot looks like (with annotations):

![](https://www.evernote.com/shard/s130/sh/ebc6be7e-5c38-4620-99d6-d47e80418d70/664b99955ba76fa9089b61916cb32869/res/b2f72be2-82fc-4aef-8188-756cf611b8b1/skitch.png)

## supported 'modifiers'

The following 'modifiers' (Key-Value pairs) are supported for bar charts:

<table class="wikitable">
                    <tbody>
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>modifiers shared with Bar Charts and Dot plots </strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> modifiers that apply to both Bar Charts, Dot Plots and Heatmap </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>gridlabel or <tt>!</tt>axis or <strong><tt>!</tt>showHeatMapColumnLabel</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> none, or any integer; 0 : hide column labels; &gt;= 1: show column labels; <strong>note</strong>: using <strong><tt>!</tt>showHeatMapColumnLabel</strong> here is recommended  </td><td style="border: 1px solid #ccc; padding: 5px;"> show heatmap column labels (note: does not work in circular modes) </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>defaultStrokeWidth </td><td style="border: 1px solid #ccc; padding: 5px;"> any value &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> stroke width that applies to both legends and the chart </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>defaultStrokeColor </td><td style="border: 1px solid #ccc; padding: 5px;"> any valid color name such as red and yellow and html hex color such as #FF00FF </td><td style="border: 1px solid #ccc; padding: 5px;"> stroke color that applies to both legends and the chart; see more about stroke colors; also see the section bellow</td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>heatmap specific</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>colorgradient or <tt>!</tt>colorspectrum </td><td style="border: 1px solid #ccc; padding: 5px;"> two or more valid colors separated by ','; a color gradient will be generated using the specified colors (see more examples bellow); this modifier is <strong>mandatory</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> valid colors include html color names (such as red, yellow, lightblue; see <a href="http://www.w3.org/TR/css3-color/#svg-color" rel="nofollow">here</a> for a complete list of supported html color names)  as well as html hex colors such as #FF00FF  </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>colorgradientMarkLabel or <tt>!</tt>colorgradientMarkLabels </td><td style="border: 1px solid #ccc; padding: 5px;"> one or more valid numbers separated by ',' such as -3,2,5,7,9,10.5; see bellow for more examples  </td><td style="border: 1px solid #ccc; padding: 5px;"> numbers to be plotted in the legend next to the color gradient </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>heatmapColumnLabel or <tt>!</tt>heatmapColumnLabels </td><td style="border: 1px solid #ccc; padding: 5px;"> one or more text strings separated by ',', such as trait 1,trait 2,control; see bellow for more examples  </td><td style="border: 1px solid #ccc; padding: 5px;"> texts to be plotted on the top of the heatmap, each text string corresponds to a column of the heatmap; <strong>NOTE</strong> not implemented yet in circular mode </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>colorGradientPixelHeight or <tt>!</tt>colorGradientHeight </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt; 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> pixel height of the color gradient in the legend, default = 100 </td></tr>
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>colorGradientPixelWidth or <tt>!</tt>colorGradientWidth </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt; 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> pixel width of the color gradient in the legend, default = 15 </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>heatmap </td><td style="border: 1px solid #ccc; padding: 5px;"> see section the !heatmap modifier </td><td style="border: 1px solid #ccc; padding: 5px;"> optional </td></tr>
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong> show data values</strong></i> </td><td style="border: 1px solid #ccc; padding: 5px;">  see section <a href="/p/evolgenius/wiki/EvolViewDatasetHeatmap#show_data_value">show data value</a> for more details  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong> unsupported modifiers </strong></i> </td><td style="border: 1px solid #ccc; padding: 5px;">  modifiers that are not supported in Heatmap </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;">  </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;">  </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;">  </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>grid </td><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;">  </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>plotwidth </td><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;">  </td></tr> 
                    </tbody>
                </table>

_**notes on preparing your datasets!!**_
1. please always use TAB to separate the modifiers and their values.
1. if a modifier is used (accidentally) multiple tiles, only the last one will be used.
1. the "data" part of this dataset can only contain two columns of tab-delimited texts; the third column, if presents, will be ignored
1. please also always use TAB to separate the columns in the data section.

## Storkes

Stroke color and width is supported in heat plot; the corresponding modifiers are _**!defaultStrokeColor**_ and _**!defaultStrokeWidth**_.

_**!defaultStrokeWidth**_ is optional with the default value of 1.

Here is an example:

![](https://www.evernote.com/shard/s130/sh/87704e67-adeb-42c0-896d-ac1bcd469cf4/197236089616b656414877675c18f407/res/cbba43c1-4efb-4c85-97e2-2cea94152b3f/skitch.png)

The corresponding dataset is here:

> \#heatmap    
>  !title	Example of heatmap    
>  !showLegends	1    
>  !defaultStrokeColor	gold    
>  !defaultStrokeWidth	2    
>  !colorgradient	green, yellow,red    
>  !colorgradientMarkLabel	0,5,10,15,20,25    
>  \# -- heatmap column labels --    
>  !showHeatMapColumnLabel	1    
>  !heatmapColumnLabels	e1,e2,e3,control    
>  \# -- heatmap --    
>  !heatmap	margin=2,colwidth=30,roundedcorner=2    
>  \# -- show data value     
>  !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start    
>  A	-2,3,5,0    
>  B	7,9,10,23    
>  C	13,15,19,8    
>  D	20,22,25,4    

Please see more about stroke color and width.

## the !heatmap modifier

The 'value' of the 'key' _**!heatmap**_ can be any combination of the following, separated by a ",":

margin=2,colwidth=30,roundedcorner=2

Please note the _**!heatmap**_ modifier is optional; if omitted, default values will be used.

<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>alternative value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> colwidth=30 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set pixel width per column ; optional; default = 20 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> margin=2 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set pixel space between columns; optional; default = 0 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> roundedcorner=1 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer &gt;= 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set rounded corner in pixels for rectangular; valid when shape=rect; optional, default = 0 </td></tr> </tbody>
                </table>

Here are examples showing how these attributes work:

<table border="1"> <tbody><tr><th>Dataset</th><th>Plot</th></tr> <tr> <td colspan="2"> <b> no <tt>!</tt>heatmap, everything is by default </b> </td> </tr> <tr> <td>  
#heatmap <br/>
 !title	Example of heatmap <br/>
 !showLegends	1<br/>
 #!defaultStrokeColor	gold<br/>
 #!defaultStrokeWidth	2<br/>
 !colorgradient	green, yellow,red<br/>
 !colorgradientMarkLabel	0,5,10,15,20,25<br/>
 # -- heatmap column labels --<br/>
 !showHeatMapColumnLabel	1<br/>
 !heatmapColumnLabels	e1,e2,e3,control<br/>
 # -- heatmap --<br/>
 #!heatmap	margin=2,colwidth=30,roundedcorner=2<br/>
 # -- show data value <br/>
 !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start<br/>
 A	0,3,5,6<br/>
 B	7,9,10,12<br/>
 C	13,15,16,19<br/>
 D	20,22,23,25<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/32e35727-6a61-4083-b3bc-190f79a60b38/34c67dd80c6f4f2b67fd75bfc80d19c8/res/b90a0f83-d4ae-4123-89b8-e0df8d06850d/skitch.png"> </td> </tr> <tr> <td colspan="2"> <b> margin=2 </b> </td> </tr> <tr> <td>  !heatmap	margin=2,colwidth=20
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/ddd4983c-0d1b-486f-8748-7bd20f0d133c/c4d990bfb9be0c48e7bd992aed86799a/res/1805b277-3d8c-4b85-9680-fb8e1cae0604/skitch.png"> </td> </tr> <tr> <td colspan="2"> <b> roundedcorner=5 </b> </td> </tr> <tr> <td>  !heatmap	margin=2,colwidth=30,roundedcorner=5
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/97ba0064-3051-4e19-a904-32725fd7bd2e/bec3e8d6e69041b64177780abe0f08cc/res/9b7e48cb-e0c3-4ccd-9ee8-4e8360d6b812/skitch.png"> </td> </tr> </tbody>
                </table>

## Show data value

The 'value' of the 'key' `**!showdataValue**` can be any combination of the following, separated by a ",":

<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;">  </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>alternative value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> show = 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> show or hide data values; optional; the data values will be shown if omitted </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontsize=12 </td><td style="border: 1px solid #ccc; padding: 5px;"> any integer </td><td style="border: 1px solid #ccc; padding: 5px;"> set font size; optional; default = 10 </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontcolor=red </td><td style="border: 1px solid #ccc; padding: 5px;"> any value color name </td><td style="border: 1px solid #ccc; padding: 5px;"> set text color; optional; default = 'black' or 'white' depending on the background color </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> fontitalic=1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> set font italic; optional; default = 0 </td></tr> </tbody>
                </table>

_**NOTE**: when 'fontcolor' is omitted, a 'black' or 'white' color will be chosen automatically depending the background color of each value in order to increase readability._

## Color gradient

Creating color gradient is very easy in EvolView by using the !colorgradient or !colorspectrum modifier. Here are a few examples:

<table border="1"> <tbody><tr><th>Dataset</th><th>Plot</th></tr> <tr> <td>  
#heatmap <br/>
 !title	Example of heatmap<br/>
 !showLegends	1<br/>
 #!defaultStrokeColor	gold<br/>
 #!defaultStrokeWidth	2<br/>
 !colorgradient	green, yellow,red<br/>
 !colorgradientMarkLabel	0,5,10,15,20,25<br/>
 # -- heatmap column labels --<br/>
 !showHeatMapColumnLabel	1<br/>
 !heatmapColumnLabels	e1,e2,e3,control<br/>
 # -- heatmap --<br/>
 !heatmap	margin=2,colwidth=30,roundedcorner=2<br/>
 # -- show data value <br/>
 !showdataValue	show=1,fontsize=12,fontitalic=0,textalign=start<br/>
 A	0,3,5,6<br/>
 B	7,9,10,12<br/>
 C	13,15,16,19<br/>
 D	20,22,23,25<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/107661f6-4182-4253-924c-36b6ead56061/50bb914607878de5b496b23a0d33a001/res/9cf50882-be0f-4ad5-831a-6c42462e2df6/skitch.png"> </td> </tr> <tr> <td>  ## -- red to white to blue --<br/>
 !colorgradient	red,white,blue<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/44d70834-aeb4-4fb0-86cc-258eb06a6f0a/c9c06609fa5ab4562c3be3bacd8fbd1c/res/5b2444ff-a1c1-4845-a3d6-d4dca88bd0e3/skitch.png"> </td> </tr> <tr> <td>  ## -- grays; only two colors here --<br/>
 !colorgradient	black,white<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/92c73c7a-edc6-494d-905d-a0aafe5b6a98/80437e42b6ee42c672162cf7ce281cd6/res/ddfd893f-6b10-4c11-9867-51961ac87e07/skitch.png"> </td> </tr> <tr> <td>  ## -- use five colors this time --<br/>
 !colorgradient	blue,red,yellow,white,green<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/f9f5d53f-5624-4886-9975-9db5ec1f0e3e/da3b7385b8910e83a2297004f790e2a2/res/79437190-9b9d-463f-9d50-d9336d878b36/skitch.png"> </td> </tr> </tbody>
                </table>

## Tick labels of the color gradient of the legend

EvolView calculates automatically where the ticks and tick labels to plot on the color gradient of the legend, based on the min and max of user data. However, the results are not always up to users' standard. Users can use modifier !colorgradientMarkLabel / !colorgradientMarkLabels to customize the tick labels.

The value of the modifier is one or more valid numbers, separated by ','. Here are some examples:

<table border="1"> <tbody><tr><th>Dataset</th><th>Plot</th></tr> <tr> <td colspan="2"> <b> color gradient tick labels are automatically positioned </b> </td> </tr> <tr> <td>  #heatmap<br/>
 !title	Example of heatmap<br/>
 !showLegends	1<br/>
 !colorgradient	blue,red,yellow,white,green<br/>
 !showHeatMapColumnLabel	1<br/>
 !heatmapColumnLabels	e1,e2,e3,control<br/>
 !heatmap	margin=1,colwidth=30,roundedcorner=0<br/>
 !showdataValue	show=1,fontsize=12,fontitalic=0<br/>
 A	-1,3,5,6<br/>
 B	7,9,10,12<br/>
 C	13,15,16,19<br/>
 D	20,22,23,25<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/e10d66b6-1306-49f5-834a-0652bc076384/e2b3583cc1de85dcf6df17749db78343/res/0988b3be-59f5-4b6b-9661-f017dd74cafb/skitch.png"> </td> </tr> <tr> <td colspan="2"> <b> customized tick labels using <tt>!</tt>colorgradientMarkLabel  </b> </td> </tr> <tr> <td>  !colorgradientMarkLabel	0,5,10,15,20,25<br/>
                     </td> <td> <img src="https://www.evernote.com/shard/s130/sh/4f531802-77bf-46c9-ba88-b7ad22ba4965/271dc8512177a4203d78e20f73019558/res/e35847a1-d5b0-4f81-837e-780b1fca73da/skitch.png"> </td> </tr> </tbody>
                </table>

