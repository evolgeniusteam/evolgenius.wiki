EvolView is an open source phylogenetic tree viewer base on JAVA and GWT

This guide is for anyone who is insteresting in modifying and customizing EvolView.

_**PLEAST NOTE: Evolgenius Team is not responsible for any consequence of modifying the EvolView code!**_

## Setup the IDE

* first, download NetBeans? 7.0.1 (the Java EE bundle) from here: http://netbeans.org/downloads/index.html
* install it; during the installation, also select to install Apache Tomcat
* then download the GWT plugin for NetBeans? 'org-netbeans-modules-gwt4nb-2.10.4.nbm' from here: http://java.net/projects/gwt4nb/downloads
* install this plugin in NetBeans

<table class="wikitable"><tbody><tr><td style="border: 1px solid #ccc; padding: 5px;"> step 1 </td><td style="border: 1px solid #ccc; padding: 5px;">  <img src="https://img.skitch.com/20111221-b33kpsc3a95hygxgqgs46ejy8w.png"> </td></tr> </tbody></table>

* download Google Web Toolkit 2.3 and unzip it to anywhere you want on your hard drive.

## Import the Evolview project

## Compile

## Test

For each release, we suggest the developers to finish these test:
* Test if bugs in previous or older releases repeated again
* Test if core funtions run good
* Test if new bugs take place

### Test Workflow

1. System Test

* Create a new user(Sing up)
* Sign in
* Sign out
* Reset password with "Forgot your password"
* Check if E-mail sending OK
* Change password again with "Acoount Settings"

2. Tree Test
* Input this tree : ((a:1,b):3,(c:1,(d:1,e:3):1):2);
* Check if leaf node 'b' disappears
* Check if Bootstrap parsed OK
* If everything OK, delete this tree

3. Test Dataset
* Input this tree : 
* Input this dataset : 
* Check if graphics OK

4. Test Export
* Export tree in original NWK format
* Export tree in other text data format
* Export tree in SVG vector graphics
* Export tree in PDF format
* Export tree in PNG and JPEG format