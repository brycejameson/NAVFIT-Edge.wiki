<img width="640" height="267" alt="NAVFIT-Edge_Hero_Banner" src="https://github.com/user-attachments/assets/71b7d56d-71b0-4813-8e06-fa21f4e76268" />


# Welcome to the NAVFIT-Edge wiki!

NAVFIT-Edge is an open-source alternative to NAVFIT98A.  NAVFIT-Edge is designed to make Sailors' lives easier with user experience (UX) improvements, more powerful validation, and maximum portability.  

NAVFIT-Edge, when downloaded from the official Github repository, has the following advantages over NAVFIT98A:

* **Open-Source**.  Anyone is free to use, modify, or incorporate the code as provided for under the MIT License. That makes NAVFIT-Edge far more agile, enabling contributors to quickly make useful adjustments and bug fixes all the way until the next generation of the Navy's performance evaluation system.  

* **Works ANYWHERE**.  No back-end server means no internet connection required!  NAVFIT-Edge and everything it makes can be stored anywhere you can store an HTML file, whether on Flankspeed, CANES, or classified networks.  In the middle of the Red Sea? Of course. On your laptop on a cross-country flight? Yep. A few hundred feet below the surface on WESTPAC?  You bet.  If you have Windows and Edge/Chrome, you can work on your reports.

* **Real-time Validation**.  NAVFIT-Edge implements [a comprehensive set of validation rules](https://github.com/brycejameson/NAVFIT-Edge/wiki/Validation-Rules) aligned with BUPERSINST 1610.10H CH-2 (26 May 2026).  Validation happens as you type.  If NAVFIT-Edge detects a problem with an entry, whether invalid or incomplete, it will highlight that field and add it to a running list of errors.

* **DOW-standard AES-256 encryption**.  NAVFIT-Edge uses a new ".NFE" file format for each summary group instead of the severely outdated, bulky, and inflexible ".ACCDB" files.  NFE files can only be created and read by NAVFIT-Edge, protecting the sensitive information from other tools or programs.  For additional protection, passphrases may be assigned by users to prevent unauthorized access to files, even when they have their own copy of NAVFIT-Edge.  Be warned:  If you forget or lose the passphrase, there's NO backdoor coded to get the files decrypted!

* **Enforced consistency in summary groups**.  Some blocks are already mandated by the EVALMAN to be consistent through all reports in the summary group.  NAVFIT-Edge only asks you type that information once, then propagates it to ALL reports in that summary group so there's no inconsistency.

* **Accessible to ordinary Sailors**.  NAVFIT-Edge drops gentle hints for Sailors as to what correct formatting looks like in most boxes so that they can focus their efforts on inputs such as the Comments blocks.  This in turn frees up administrators and reviewers to focus on quality writing as opposed to technical compliance.
