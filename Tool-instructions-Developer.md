## Summary Instructions for developers on how to install acedit
This page provides instructions on how to install and test the *acedit* for developers.

## Installation 

### Install Eclipse with the necessary plug-ins

The [Eclipse Distribution with Epsilon](http://www.eclipse.org/epsilon/download/) is recommended, which contains all the prerequisites for the *acedit*.

### Install the Assurance Case Argument Editor

The next step is to download the acedit projects into your eclipse workspace. The source code is available in this website. 
 * Clone this repository in the a folder in your local machine: 
 `git clone https://github.com/arapost/acedit.git`
 * In Eclipse:
    *   File -> import -> project from Git
    *   Clone uri
    *   In URI field add the repository uri: https://github.com/arapost/acedit.git
    *   press Next till the end of the wizard

## Test the tool

After you successfully install the the necessary plug-ins and the code you must be able to test the tool by executing the following steps:

*  Launch a new eclipse instance from the "Run - Run Configurations..." menu and select Eclipse application. Select the Arguments tab and replace existing memory VM arguments with the following "-XX:PermSize=64M -XX:MaxPermSize=128M -Xms512M -Xmx1024M"
   *  select File->new->project
   *  select General-> Project
   *  select next and give a name to your project
   *  select finish
   *  press right click in the created project
   *  select New->Other
   *  in the pop up wizard type GSN
   *  select GSN1 diagram
   * select Next-> Finish

You must be able to see the acedit editor in your workspace and start testing the tool!