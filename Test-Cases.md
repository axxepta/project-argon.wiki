As described in 
[Creating and Running Automated Tests] (https://www.oxygenxml.com/doc/versions/18.0/ug-author/topics/automated-tests-1.html),
for unit tests with Oxygen you have to include all JAR files from the Oxygen lib folder (and the jnidispatch.dll
from a subfolder) in the project's build path, with the oxygen.jar (or oxygenAuthor.jar) at first position.

As the Oxygen SDK's JAR file is also called oxygen.jar, you should rename the program's JAR to another name.

These files are not included in the repository and have to be copied from your installation of Oxygen.

Likewise, the licence has to be provided by you. In the unit test to the TreeUtils class, we make use of this by loading
the licence from a text file, which contains it in the form as it is provided by Syncrosoft (with empty lines between each
line of content). That is the expected form, as you can also see in the example in
[Creating and Running Automated Tests] (https://www.oxygenxml.com/doc/versions/18.0/ug-author/topics/automated-tests-1.html).