## Overview

Use the [Semester-Vulnerability-Scraper](https://github.com/ACNS-CyberSecurity-Internship/Semester-Vulnerability-Scraper) project wiki on the intern GitHub as an example of what to do if you have questions or if certain material is not covered. Otherwise, use your best judgement based on what this guide covers already.  

This style guide is not a be-all-end-all solution and should be updated when new concepts arise and are not covered here or if it is decided that it is best to change the original guide. If you make any major additions or changes to this guide, put your name and the date in the “Last Edited By” and “Last Edited Date” sections at the top of this document. 

This is not a tutorial for _how to write English_, but we will cover effective communication.

Any documentation should answer three questions for a project:  
* What does it do?  
* How does it do that? 
* Why does it do that? 

When documenting a project, the answers to these three questions should be prevalent in most sections of documentation. 

***

## Explaining the “What does it do?” 

The questions “what does it do” and “how does it do that” may be difficult for some to explain at first even if we conceptually understand that the questions are different. However, I will attempt to show how they differ here and in the following section. 

The answer to “what does it do?” is most often found within the name of the project or the file name of a script or application. This will almost always involve a descriptive adjective such as scraper, scanner, parser, formatter, burner, etc. in context of a name or title. Otherwise, it will look something like the example below. 

**Example:** There is a page on the [Semester-Vulnerability-Scraper GitHub wiki](https://github.com/ACNS-CyberSecurity-Internship/Semester-Vulnerability-Scraper/wiki/Get-Manager) that explains a function called get_manager(). This is how the “what” is explained there: “The get_manager() function takes a string that specifies a folder and returns the corresponding manager.” 

We do not describe _how_ the actions are being accomplished but only _what_ actions are taking place.

***

## Explaining the “How does it do that?”

The answer to “how does it do that?” is often ninety percent of the writing that goes into documentation. This is the most intuitive question to answer in a project’s documentation. When answering this question, be sure you are staying on track and always tie back to the “what” that you are explaining. 

**Example:** In reference to the get_manager() function: “We do this by referencing the hard-coded folder_manager_mapping dictionary and retrieving the corresponding manager value based on the provided folder. If a key that is inputted is not found in the dictionary, the string 'NULL' is returned instead.” 

***

## Explaining the “Why does it do that?” 

This question can also be rephrased as something like “why are we doing this?” or “why does this exist?”. The answer to “why does it do that?” is most often found under a section heading that reads something along the lines of “Project Purpose”. 

***Example:*** In reference to the get_manager() function: “We do this because we need to find out which managers are responsible for which scan folder so that we can get the vulnerability information to the proper manager.” 

***