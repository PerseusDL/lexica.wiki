# About The Perseus Digital Library lexica repo
## **Contents**  
This is an development repo for the source files for two specific Perseus documents: 

1. The LSJ9 Perseus edition  
http://www.perseus.tufts.edu/hopper/text?doc=Perseus%3atext%3a1999.04.0057  
Henry George Liddell. Robert Scott. A Greek-English Lexicon. revised and augmented throughout by. Sir Henry Stuart Jones. with the assistance of. Roderick McKenzie. Oxford. Clarendon Press. 1940.

2. The Lewis and Short Latin Dictionary  
http://www.perseus.tufts.edu/hopper/text?doc=Perseus%3atext%3a1999.04.0059  
A Latin Dictionary. Founded on Andrews' edition of Freund's Latin dictionary. revised, enlarged, and in great part rewritten by. Charlton T. Lewis, Ph.D. and. Charles Short, LL.D. Oxford. Clarendon Press. 1879.

## **Status**  
These two files were not included in the Perseus source data downloads (http://www.perseus.tufts.edu/hopper/opensource/download) as there was extensive work that needed to be done to address formatting inconsistencies and other problems.  
These files were frequently requested by researchers, app developers, and other end users, and we began the practice of distributing the files on an informal ad hoc basis.  
Once we began the from the old Perseus Java Hopper open source releases to PerseusDL on GitHub, it was clear that we should not continue to distribute these under a separate workflow, as it was not always clear what, if any, license was attached to the data.  
Accordingly, the files were moved to this repo. At that time, some regularization clean up was done on citations to address one area of known issues.

## **Limitations**  
The Greek is still in beta code, not Unicode.  
The LSJ9 file is split because of the size of the original file, which is not ideal.  
There are known inconsistencies with tagging and related markup, as well as silent data entry errors. 
This is not the same data as is currently hosted on the Perseus Digital Library: there may be changes in these files that are not visible on the Perseus site.
[...]

## **Making changes and reporting errors**  
If you know of an error in the Perseus edition of the LSJ9 or the Perseus edition of the Lewis & Short, we recommend the following:  

If you are comfortable with GitHub  
* Create an issue in this repository. Please include as much information as possible, including links to Perseus that fully describe the problem. You need not do anything further.    
* After creating the issue, you may feel free to clone this repo, create a branch that references your issue number, make any corrections, and enter a pull request. In the case of extensive edits, please inform us if you wish to receive a credit line in the file for your change.  

If you are not comfortable with GitHub  
* Please email the [Perseus Webmaster](mailto:perseus_webmaster@tufts.edu) and we will create an issue on your behalf. As above, please include as much information as possible, including links to Perseus that fully describe the problem. 
* In the case of extensive edits, you may request a credit line in the file.  

## **May I reuse this?**  
Yes, according to the terms in the [readme file](https://github.com/PerseusDL/lexica/blob/master/CTS_XML_TEI/perseus/pdllex/lat/ls/README.md).  
We ask in all cases that you respect the work of those who funded and curated this data and preserve the header(s) of the files. If you have questions about credits for a derivative work, please create an issue or email the [Perseus Webmaster](mailto:perseus_webmaster@tufts.edu).