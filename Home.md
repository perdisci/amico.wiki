## Overview ##

**AMICO** is a malware download classification tool that can be deployed in large networks. It reconstructs executable files (e.g., EXE, DLL, DMG, APK, JAR, etc.) from the network traffic and determines if they are malicious or not based on their _provenance information_. 

To classify a file download event, AMICO looks at **who** is downloading **what** and from **where**, rather than analyzing the content of the downloaded files.

For more technical information, please refer to this [ESORICS 2013 research paper](http://www.perdisci.com/publications/publication-files/amico.pdf)

**Code**: The latest code, which reconstructs and classifies file dumps other than Windows PE executables, is in the `dev` branch (the `older_code` branch contains the original code dedicated to reconstructing only Windows PE files).

For more information on how to use and deploy AMICO, please go through the Wiki pages. This is an initial release of the system and we will keep refining the code and documentation. Please open a new Issue if you experience any problems.

If you are deploying AMICO in a large _university-like campus network_ and would like to share your experience, report problems, or know more about our own deployment, please contact us at (**perdisci [-at-] cs.uga.edu**).

You can also visit our [AMICO-Security Blog](http://amico-security.blogspot.com/).

## SETUP AND DEPLOYMENT ##
Please refer to our project's Wiki for detailed information about system requirements, 
setup, and deployment guidelines.


## LICENSING ##
The code under the "older_code" branch is released under BSD license. Please refer to the COPYING file under that branch fore details.

Notice that code in other directories, such as "tags/amico-1.0" and "branches/experimental", is currently released under GNU GPL.

