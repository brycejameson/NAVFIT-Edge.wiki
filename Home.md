Welcome to the NAVFIT-Edge wiki!

NAVFIT-Edge is an open-source alternative to NAVFIT98A.  NAVFIT-Edge is designed to make Sailors' lives easier with user experience (UX) improvements, more powerful validation, and maximum portability.  

NAVFIT-Edge, when downloaded from the official Github repository, has the following advantages over NAVFIT98A:

* Open-Source.  Anyone is free to use, modify, or incorporate the code as provided for under the MIT License. That makes NAVFIT-Edge far more agile, enabling contributors to quickly make useful adjustments and bug fixes all the way until the next generation of the Navy's performance evaluation system.  

* Works ANYWHERE.  No internet connection required!  Can be stored anywhere you can store an HTML file.  In the middle of the Red Sea? Of course. On your laptop on a cross-country flight? Yep. A few hundred feet below the surface on WESTPAC?  You bet.  If you have Windows and Edge/Chrome, you can work on your reports.

* Real-time Validation.  Validation happens as you type.  If NAVFIT-Edge detects a problem with an entry, whether invalid or incomplete, it will highlight that field and add it to a running list of errors.

* DOW-standard AES-256 encryption.  NAVFIT-Edge uses a new ".NFE" file format for each summary group instead of the severely outdated, bulky, and inflexible ".ACCDB" files.  NFE files can only be created and read by NAVFIT-Edge, protecting the sensitive information from other tools or programs.  For additional protection, passphrases may be assigned by users to prevent unauthorized access to files, even when they have their own copy of NAVFIT-Edge.  Be warned:  If you forget or lose the passphrase, there's NO backdoor coded to get the files decrypted!

* Enforced consistency in summary groups.  Some blocks are already mandated by the EVALMAN to be consistent through all reports in the summary group.  NAVFIT-Edge only asks you type that information once, then propagates it to ALL reports in that summary group so there's no inconsistency.

* Accessible to ordinary Sailors.  NAVFIT-Edge drops gentle hints for Sailors as to what correct formatting looks like in most boxes so that they can focus their efforts on inputs such as the Comments blocks.  This in turn frees up administrators and reviewers to focus on quality writing as opposed to technical compliance.

About NAVFIT-Edge
NAVFIT-Edge is a browser-based, open source replacement for NAVFIT98A. It implements a comprehensive set of validation rules aligned with BUPERSINST 1610.10H CH-1 (16 Dec 2025). Despite being run in a Microsoft Edge or Google Chrome window, all saved data stays in your files — nothing is transmitted to or saved on a "back-end" server.

File Format (.nfe)
A .nfe file contains a single summary group of reports. Files are always AES-256 encrypted to keep them opaque to ordinary tools and apps; this default encryption is portable between machines and is not real access control. For actual protection against other people opening the file, a user saves it to locations only they have access to or sets an optional passphrase which can be given to other users.

Report Navigation
Use the report tabs at the top of the editor to switch between reports in a group. Use the ＋ tab to add a new report. The Summary Group Review screen shows RSCA, group-consistent fields, and all reports' grades on one screen for group-level adjustment.

Filename Convention
Default filenames are auto-generated as PAYGRADE_RSLASTNAME_ENDDATE_OCCASION.nfe, e.g., E6_SMITH_26NOV15_PERIODIC.nfe.

SSN Handling
SSNs are stored as 9 digits (no hyphens) and displayed/printed in ###-##-#### format automatically.

Date Format
All dates use YYMMMDD format (e.g., 24JAN15 = January 15, 2024).

Print Instructions
Print at 100% scale on 8.5×11 paper. You may need to disable browser headers/footers.

Keyboard Shortcuts
Ctrl+S — Save  |  Ctrl+P — Print preview  |  Esc — Close modal
