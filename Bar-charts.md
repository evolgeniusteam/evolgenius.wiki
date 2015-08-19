## bar charts overview

_**NOTE**   _
_please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._

Bar charts will be displayed next to leaf labels. For example:

![](https://lh5.googleusercontent.com/-QTqELAbTGlI/Uabpm3TmeqI/AAAAAAAAAEU/qXAD8aHVR2o/w465-h236-no/ev.barcharts.001.png)

Multiple bar-chart datasets can be uploaded to a tree and shown next to each other; uploaded datasets can be managed using the control panel:

![](https://lh5.googleusercontent.com/-YRRm4Qv9LNY/UabuX7N45yI/AAAAAAAAAFA/cQ-ER4xbUws/w567-h284-no/ev.barcharts.002.png)

## supported 'modifiers'

The following 'modifiers' (Key-Value pairs) are supported for bar charts:

<table class="wikitable">
                    <tbody>
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr>
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated text</td><td style="border: 1px solid #ccc; padding: 5px;"> Legend texts; for example 'group_a,group_b,group_c'</td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;"> rect or circle or star </td><td style="border: 1px solid #ccc; padding: 5px;"> shapes to be plotted before the legend texts; default = rect </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated color codes or names</td><td style="border: 1px solid #ccc; padding: 5px;"> colors to be applied to the shapes specified by LegendStyle; for example 'red,green,yellow' ; note the number of colors should match the number of legend fields</td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>none pie chart modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> modifiers that apply to all charts except pies </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>PlotWidth  </td><td style="border: 1px solid #ccc; padding: 5px;"> integer &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> pixel width of the dataset on canvas </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>itemHeightPX or <tt>!</tt>barHeightPX </td><td style="border: 1px solid #ccc; padding: 5px;"> integer &gt; 0 </td><td style="border: 1px solid #ccc; padding: 5px;"> pixel height of each bar; see examples bellow </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>itemHeightPCT or <tt>!</tt>barHeightPCT </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 1 to 100 </td><td style="border: 1px solid #ccc; padding: 5px;"> percentage of available height taken by each bar; see examples bellow </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>grid </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> show a background grid </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>gridlabel or <tt>!</tt>axis </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> show the values corresponding to the grid lines </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>bar charts specific</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td>
                        </tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>align or <tt>!</tt>alignIndividualColumn </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> align individual columns if the bars are stacked </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Fanplot or <tt>!</tt> Fan </td><td style="border: 1px solid #ccc; padding: 5px;"> none </td><td style="border: 1px solid #ccc; padding: 5px;"> works only with circular tree; see examples bellow </td></tr> 
                        <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>new: show data values</strong></i> </td><td style="border: 1px solid #ccc; padding: 5px;">  see section show data value for more details  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> 
                    </tbody>
                </table>

### notes on preparing your datasets!!

1. please always use TAB to separate the modifiers and their values.
1. some modifiers should not be used in combination, e.g. !itemHeightPX and !itemHeightPCT. However if both are used (accidentally), only !itemHeightPX be used.
1. if a modifier is used (accidentally) multiple tiles, only the last one will be used.
1. the "data" part of this dataset can only contain two columns of tab-delimited texts; the third column, if presents, will be ignored
1. please also always use TAB to separate the columns in the data section.

## some examples

the tree :

> (A:0.1,(B:0.2,(C:0.3,D:0.4)100:0.05)100:0.1)90:0.43;

<table border="1"> <tbody><tr> <th>Dataset</th> <th>Plot</th> </tr> <tr> <td> <blockquote> 
 ##barplots<br/>   
 !groups	2009,2010,2011   <br/>
 !colors	lightblue,yellow,green<br/>   
 !showLegends	1   <br/>
 !plotwidth	100   <br/>
 !style	rect   <br/>
 !title	an example of bar plots   <br/>
 A	2,3,1   <br/>
 B	10,20,1   <br/>
 C	8,9,2   <br/>
 D	20,3,4   <br/>
</blockquote></td> <td> 
                    <img src="https://www.evernote.com/shard/s130/sh/4d3d4285-50f2-46a7-9262-0241232e0da7/06693da8232dc7b49a06b83f88ad9a16/res/54f2b7fb-3cc3-4e9a-9490-cec0a681767c/skitch.png"> </td></tr> <tr><td> <blockquote>
 ## turn grid on   <br/>
 !grid   <br/>
</blockquote></td> <td> 
                    <img src="https://www.evernote.com/shard/s130/sh/0aac8ff7-d1f2-47c1-8a0d-65dd38042467/54729bc99c598a52a72ebec537444607/res/eadcb4b7-26e5-4549-b2cd-89f11a939108/skitch.png"> </td></tr> <tr><td> <blockquote> 
 ## turn grid on   <br/>
 ## align individual columns   <br/>
 !grid   <br/>
 !align   <br/>
</blockquote></td><td> 
                    <img src="https://www.evernote.com/shard/s130/sh/02ca202c-273a-4ea8-a9f9-6bb27c695edb/9b4ddc6845a59fbcb9c0d442bda9acb5/res/5b3d127b-c0fe-4309-a0f1-2ccfadae5e30/skitch.png"> </td></tr> <tr><td> <blockquote> 
 ## fan plot of the bars in circular mode   <br/>
 !Fanplot   <br/>
</blockquote></td><td> 
                    <img src="https://www.evernote.com/shard/s130/sh/7bc87909-f53e-405c-a36b-8e523607db36/b8f92e82314be695bda4964534d4ec83/res/c59ce1f2-b19a-40fc-84c3-4a020ecd9ad4/skitch.png"> </td></tr> <tr><td> <blockquote> 
 ## grid and grid label   <br/>
 !groups	group 1,group 2,group 3   <br/>
 !colors	#028482,#7ABA7A,#B76EB8   <br/>
 !grid   <br/>
 !gridlabel   <br/>
 A	8,13,5   <br/>
 B	10,20,7   <br/>
 C	8,9,7   <br/>
 D	20,5,20   <br/>
</blockquote></td><td> 
                    <img src="https://lh3.googleusercontent.com/-BQuJsUwk0hw/Uab1vRYZPII/AAAAAAAAAGQ/5EFFsRaGTNA/w394-h339-no/ev.barcharts.004.png"> </td></tr> <tr><td> <blockquote> 
 ## fan plot of the bars in circular mode   <br/>
 ## and align individual columns   <br/>
 !groups	group 1,group 2,group 3 <br/>  
 !colors	#028482,#7ABA7A,#B76EB8   <br/>
 !fanplot   <br/>
 !align   <br/>
 A	8,13,5 <br/>  
 B	10,20,7   <br/>
 C	8,9,7   <br/>
 D	20,5,20   <br/>
</blockquote></td><td>
                    <img src="https://lh3.googleusercontent.com/-XcbQV79KtWw/Uab0LHLJCgI/AAAAAAAAAFk/tG07W3EVTOc/w394-h336-no/ev.barcharts.003.png"> </td></tr> 
                    </tbody>
                </table>