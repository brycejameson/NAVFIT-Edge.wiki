> [!NOTE]
> NAVFIT-Edge is unaffected by the latest update to NAVFIT98Av33 in Patch 2. NAVFIT-Edge can read XML files using these steps whether the NAVFIT98A database is in the old OR new format.  No extra conversion tool needed.

NAVFIT-Edge imports from the XML export format produced by Microsoft Access .accdb files, the NAVFIT98A storage format. Follow these steps to export that data:

1. Open the .accdb file containing NAVFIT98A data using Microsoft Access and select "Reports"

<img width="542" height="401" alt="Screenshot 2026-07-11 125113" src="https://github.com/user-attachments/assets/ec5ca23d-5cc8-4a2e-9dbb-42e17072700d" />

2. From the menu, select External Data → More (in the Export section) → XML File.

<img width="671" height="482" alt="Screenshot 2026-07-11 125456" src="https://github.com/user-attachments/assets/397bde7d-29ca-4943-9bd3-d880f59ba3fc" />

3. Accept the default filename or choose a path for (Reports.xml) and click OK.

4. When prompted, you may also export the schema (Reports.xsd) — NAVFIT-Edge does not require it, but it is useful for reference.

5. Click "Import XML File" in NAVFIT-Edge and select the exported "Reports.xml" (or whatever name you selected) file.