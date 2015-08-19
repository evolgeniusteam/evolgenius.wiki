_**NOTE**_   
_please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._

Branch colors will be applied to tree branches. Similar to pie charts, multiple datasets for branch colors can be uploaded to a tree, but only one can be shown at a time.

Here is an example:

![](https://lh5.googleusercontent.com/--LA0DMV_SSU/UaccaqHczLI/AAAAAAAAAJw/dJLpWR9lH3o/w829-h711-no/ev.branch.001.png)

## supported modifiers

Supported Key-Value pairs for pie charts:

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated text</td><td style="border: 1px solid #ccc; padding: 5px;"> Legend texts; for example 'group_a,group_b,group_c'</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;"> rect or circle or star </td><td style="border: 1px solid #ccc; padding: 5px;"> shapes to be plotted before the legend texts; default = rect </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated color codes or names</td><td style="border: 1px solid #ccc; padding: 5px;"> colors to be applied to the shapes specified by LegendStyle; for example 'red,green,yellow' ; note the number of colors should match the number of legend fields</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> 
                    </tbody>
                </table>

## data and examples

Data are usually tab-delimited three-column texts, with the third column optional.

Here we use the tree:   
> (chicken,((mouse,rat),(chimp,human)));

### first column: the location   
the first column dictates where the data to be plotted. It usually contains the name of a leaf node, or two leaf names separated by a ','.   
* one single leaf name dictates that the data will be plotted on / next to / under the leaf or the branch connecting directly to the leaf node
* two leaf names, on the hand, dictates that the data will be displayed on the branch representing the last common ancestor of the two leaf nodes
For example:   
* chicken
* mouse,human

### second column: color to be applied

### third column: optional commands to change the default behavior of current line

By default, the color will only apply to the specified branch; for example:

<table border="1">
                    <tbody><tr> <th>Dataset</th> <th>Plot</th> </tr> <tr> <td>
 ## branch color/ styles <br/>
 human	red<br/>
</td> <td> 
                        <img src="https://www.evernote.com/shard/s130/sh/eb96d28c-6588-4489-8567-9cf875f52ed3/b007594bfb43eedbce2b541d972312d7/res/83eff3ef-ddbb-4084-a1d6-9d86c7d52542/skitch.png"> </td> </tr> 
                    </tbody>
                </table>

By adding a third column, the default behavior can be changed. Here is a list of choices of this column:

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Option</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> ad </td><td style="border: 1px solid #ccc; padding: 5px;"> apply color to all descendants </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> prefix </td><td style="border: 1px solid #ccc; padding: 5px;"> apply color to all branches connecting leaf nodes whose name starts with the string specified by the first column </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> suffix </td><td style="border: 1px solid #ccc; padding: 5px;"> apply color to all branches connecting leaf nodes whose name ends with the string specified by the first column </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> anywhere </td><td style="border: 1px solid #ccc; padding: 5px;"> apply color to all branches connecting leaf nodes whose name contains the string specified by the first column </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> toroot </td><td style="border: 1px solid #ccc; padding: 5px;"> apply color to all branches connecting the leaf node and parent nodes all the way to the root </td></tr> 
                    </tbody>
                </table>

See examples bellow:

<table border="1"> <tbody><tr> <th>Dataset</th> <th>Plot</th> </tr> <tr> <td>  
 ## branch color <br/>
 human,mouse	red	ad<br/>
  </td> <td> 
                    <img src="https://www.evernote.com/shard/s130/sh/9aa107e7-dda5-43dc-bb12-959393006fbf/1024a2bea6bc99145616028a90c9a784/res/72c62775-ac94-4542-a349-c639079226e5/skitch.png"> </td></tr> <tr><td>  
 ## branch color<br/>
 ch	red	prefix<br/>
  </td> <td> 
                    <img src="https://www.evernote.com/shard/s130/sh/c5905460-209b-406f-9256-c2e4b2bbb5a7/671e853824d0e8922381580168fcb874/res/4531a011-9561-42d5-80fc-06b4a65587d0/skitch.png"> </td></tr> <tr><td>  
 ## branch color<br/>
 n	red	suffix<br/>
  </td> <td> 
                    <img src="https://www.evernote.com/shard/s130/sh/9b8435a6-ef21-4f3d-9ffc-3b84ead79bf0/2d9330c9252e276f5431e335ef57d3f6/res/8b844c94-9f96-497f-b3f1-8a2211c4f19c/skitch.png"> </td> </tr> <tr><td>  
 ## branch color from specified leaf node to the root<br/>
 human	red	toroot<br/>
  </td> <td> 
                    <img src="https://lh3.googleusercontent.com/-qcACUqEbttE/U6GmW5oQLzI/AAAAAAAAAWI/oe71SEMuImo/w219-h191-no/Screen+Shot+2014-06-18+at+16.45.27.png"> </td> </tr> 
                    </tbody>
                </table>

