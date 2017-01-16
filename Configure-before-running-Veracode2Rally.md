#Configuring Veracode2Rally#

Before running Veracode2Rally, it must be configured to map a Veracode project with its corresponding Rally project. Configuration information is stored in an XML file called "veracode2rally_config.xml". 

The recommended method to enter this data is through the included application "veracode2rallyConfig.jar". When using this utility it is best to use the Oracle version of java, not OpenJDK. Launch the application by entering:

    java -jar veracocde2rallyConfig.jar

to view the main screen.

![](http://i.imgur.com/vFs1ovG.png)

The file created should be named veracode2rally_config.xml file should and saved to the resources folder of the veracode2rally application folder.

Each tab represents specific configuration  for Veracode2Rally
