<h3>Stoke color and width</h3>
                <p><strong><i>NOTE</i></strong> </p>                
                <p><i>please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary.</i> </p>
                <p>One potential use of stroke colour is to make hollowed shapes like the following: </p>
                <blockquote>
                    <img src="https://lh6.googleusercontent.com/-jvVCcDS3cks/U0zs20Ohy1I/AAAAAAAAARQ/xOnr6Q9Ku58/w236-h128-no/EvolView___my_projects_and_trees.png"> 
                </blockquote>
                <p>The tree: </p>
                <pre class="prettyprint"><span class="pun">(</span><span class="pln">A</span><span class="pun">:</span><span class="lit">0.1</span><span class="pun">,</span><span class="pln">B</span><span class="pun">:</span><span class="lit">0.2</span><span class="pun">,(</span><span class="pln">C</span><span class="pun">:</span><span class="lit">0.3</span><span class="pun">,</span><span class="pln">D</span><span class="pun">:</span><span class="lit">0.4</span><span class="pun">)</span><span class="lit">100</span><span class="pun">:</span><span class="lit">0.5</span><span class="pun">)</span><span class="lit">90</span><span class="pun">:</span><span class="lit">0.43</span><span class="pun">;</span></pre>
                <pre> ##color strips
 !defaultstrokewidth	1
 <p></p><p>!type	rect,star,triangle,rect
 !showlegends	0
 A	white:grey,white:blue
 B	white:red
 C	white:grey
 D	white:red
 </p></pre>
                <p>In <a href="/p/evolgenius/wiki/EvolView">EvolView</a>, the colour attribute of an object can be written as : </p>
                <pre class="prettyprint"><span class="pln">fill_color</span><span class="pun">[:</span><span class="pln">stroke_color</span><span class="pun">]</span></pre>
                <p>When the stroke_color is omitted, no stroke will be drawn. </p>
                <h3>default stroke width</h3>
                <p>By default, a stroke width of '1' (one pixel) will be used; this can be changed by using a modifier: </p>
                <pre class="prettyprint"><span class="pun">!</span><span class="pln">defaultStrokeWidth &nbsp; &nbsp;stroke_width_value</span></pre>
                <p>Note this value will be applied to all shapes. </p>
                <h3>default stroke color</h3>
                <p>A default colour can also be specified by the following modifier: </p>
                <pre class="prettyprint"><span class="pun">!</span><span class="pln">defaultStrokeColor &nbsp; valid_stroke_color</span></pre>
                <p>and it will be applied to shapes without user-supplied stroke colours. </p>
                <h3>more examples</h3>
                <p>The following are more examples: </p>
                <table border="1">
                    <tbody>
                        <tr>
                            <th>Dataset</th> 
                            <th>Plot</th> 
                        </tr>
                        <tr>
                            <td>
                                <pre> ##color strips
 !defaultstrokewidth	2
 !type	rect,circle,star,triangle
 !showlegends	1
 A	red,green,blue:red
 B	purple,darkred,lightgreen
 C	lightblue
 D	darkgreen,grey,pink 
                                </pre> 
                            </td> 
                            <td>
                                <img src="https://lh4.googleusercontent.com/-qtqj7Hu0Hvg/U0zzmFxoosI/AAAAAAAAAR8/059IuaMIbg8/w533-h195-no/EvolView___my_projects_and_trees.png"> 
                            </td> 
                        </tr>
                        <tr> 
                            <td> 
                                <pre> ##color strips
 !defaultstrokewidth	2
 !defaultstrokecolor	gold
 !type	rect,circle,star,triangle
 !showlegends	1
 A	red,green,blue:red
 B	purple,darkred,lightgreen
 C	lightblue
 D	darkgreen,grey,pink

                                </pre> 
                            </td> 
                            <td>
                                <img src="https://lh6.googleusercontent.com/-88kDoZGmmwA/U0z0hQBAO6I/AAAAAAAAASc/IHU7sjgF1Lg/w540-h178-no/EvolView___my_projects_and_trees.png">
                            </td> 
                        </tr>
                        <tr>
                            <td>
                                <pre> ## a bar plot 
 !groups	group 1,group 2,group 3
 !colors	#028482,#7ABA7A:red,#B76EB8
 !align
 !itemHeightPCT	60
 A	8,13,5
 B	10,20,7
 C	8,9,7
 D	20,5,20                                
                                </pre> 
                            </td> 
                            <td>
                                <img src="https://lh5.googleusercontent.com/-Q0UYVsgcex8/U0z1kp_nAjI/AAAAAAAAATE/GgTB00GDHL4/w405-h199-no/EvolView___my_projects_and_trees.png">
                            </td> 
                        </tr> 
                    </tbody>
                </table>
                <p>Have fun!! </p>