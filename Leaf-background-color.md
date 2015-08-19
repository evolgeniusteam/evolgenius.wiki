_**NOTE**_   
_please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._

leafbackground colors will change the colors of leaf background. Similar to branch colors, multiple datasets can be uploaded to a tree, but only one can be shown at a time.

Here is an example:

![](https://lh3.googleusercontent.com/-u4LeNzBt5Vc/Uac1TQMO4zI/AAAAAAAAAKE/oLUKiu4D36Q/w782-h659-no/ev.bkcolor.001.png)

## supported modifiers

Supported Key-Value pairs for pie charts:

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Key</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Value</strong> </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <i><strong>universal modifiers</strong></i>  </td><td style="border: 1px solid #ccc; padding: 5px;"> </td><td style="border: 1px solid #ccc; padding: 5px;"> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Groups or <tt>!</tt>LegendText </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated text</td><td style="border: 1px solid #ccc; padding: 5px;"> Legend texts; for example 'group_a,group_b,group_c'</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendStyle or <tt>!</tt>Style  </td><td style="border: 1px solid #ccc; padding: 5px;"> rect or circle or star </td><td style="border: 1px solid #ccc; padding: 5px;"> shapes to be plotted before the legend texts; default = rect </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>LegendColors or <tt>!</tt>Colors </td><td style="border: 1px solid #ccc; padding: 5px;">comma separated color codes or names</td><td style="border: 1px solid #ccc; padding: 5px;"> colors to be applied to the shapes specified by LegendStyle; for example 'red,green,yellow' ; note the number of colors should match the number of legend fields</td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>Title or <tt>!</tt>Legend </td><td style="border: 1px solid #ccc; padding: 5px;"> text </td><td style="border: 1px solid #ccc; padding: 5px;"> title of the legend; default = name of the dataset </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>ShowLegends </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 or 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> 0 : hide legends; 1 : show legends </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> <tt>!</tt>opacity </td><td style="border: 1px solid #ccc; padding: 5px;"> float number between 0 to 1 </td><td style="border: 1px solid #ccc; padding: 5px;"> opacity of the dataset </td></tr> 
                    </tbody>
                </table>

## data and examples

Data are usually tab-delimited three-column texts, with the third column optional.

### first column: the location   
the first column dictates where the data to be plotted. It usually contains the name of a leaf node, or two leaf names separated by a ','.   
* one single leaf name dictates that the data will be plotted on / next to / under the leaf or the branch connecting directly to the leaf node
* two leaf names are often used in combination with an 'ad' at the third column; see the section 'third column' for more details.

For example:   
* chicken
* mouse,human

### second column: color to be applied
### third column: optional commands to change the default behavior of current line

By default, the color will only apply to the specified leaf label; for example:

the tree:

> (chicken,((mouse,rat),(chimp,human)));

<table border="1"> 
                    <tbody><tr> <th>Dataset</th> <th>Plot</th> </tr> <tr> <td>
 ## leaf background color<br/>
 mouse	red<br/>
</td><td> 
                    <img src="https://www.evernote.com/shard/s130/sh/16cfca45-4a27-4f0b-8e91-7fe9ff383186/616179c9c839f22f0c502d3ae3e75918/res/1615093d-b41d-4a27-b6a8-4def78fd949e/skitch.png"> </td></tr> 
                    </tbody>
                </table>

By adding a third column, the default behavior can be changed. Here is a list of choices of this column:

<table class="wikitable">
                    <tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Option</strong> (case insensitive) </td><td style="border: 1px solid #ccc; padding: 5px;"> <strong>Description</strong> </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> ad </td><td style="border: 1px solid #ccc; padding: 5px;"> apply background color to the leaf labels of all descendants </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> prefix </td><td style="border: 1px solid #ccc; padding: 5px;"> apply background color to all leaf labels that start with the string specified by the first column </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> suffix </td><td style="border: 1px solid #ccc; padding: 5px;"> apply background color to all leaf labels that end with the string specified by the first column </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> anywhere </td><td style="border: 1px solid #ccc; padding: 5px;"> apply background color to leaf labels that contain the string specified by the first column </td></tr> 
                    </tbody>
                </table>

For example:

<table border="1"> 
                    <tbody><tr> <th>Dataset</th> <th>Plot</th> </tr> <tr><td>  
 ## leaf background color<br/>
 human,mouse	lightblue	ad<br/>
  </td><td> 
                        <img src="https://www.evernote.com/shard/s130/sh/de0e321a-a466-49ff-accd-96fe56af3943/a1713af3227f1b92028025da1c1dd671/res/ec8411e1-c751-4413-a924-29898686fcd7/skitch.png"> </td></tr> <tr><td>  
 ## leaf background color<br/>
 mouse,human	grey	ad<br/>
 ch	yellow	prefix<br/>
  </td><td> 
                        <img src="https://www.evernote.com/shard/s130/sh/1c2587f9-0595-4dcc-9cf3-a2a45dc7645b/2d80981fcbbdf87aad3c37c667715fd1/res/2762b683-8636-481d-b318-6a0cc81d24ef/skitch.png"> </td></tr> <tr><td>  
 ## leaf background color<br/>
 chicken,human	grey	ad<br/>
 n	blue	suffix<br/>
  </td><td> 
                        <img src="https://www.evernote.com/shard/s130/sh/a8b7dbb2-a449-4d21-9f21-458569a4159c/13e81bc60f07de06f6ffb0abfe2a2e96/res/b35b83ea-3b8c-4e21-8b7e-88e7442884f7/skitch.png"> </td></tr>
                    </tbody>
                </table>


