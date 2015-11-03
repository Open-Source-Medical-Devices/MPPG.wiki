# Overview

The MPPG #5 Profile Comparison Tool can be used whenever water-tank scans are taken for commissioning or QA purposes. The tool was designed with the AAPM MPPG #5 tests in mind, but may be used throughout commissioning process and during annual QA scans. The tool can be used to analyze linear scans of any kind, including depth-dose curves, inline profiles, crossline profiles and diagonal scans.

# Supported Scanning Systems #
The MPPG #5 Profile Comparison Tool has been tested with the following scanning tank systems:
* IBA Blue Phantom 2 & OmniPro-Accept Software
Additional scanning systems may be supported. Support will depend on how the coordinate system is defined in the scanning software. It will also depend on the available file export formats. 

# Supported Export Formats
The MPPG #5 Profile Comparison Tool accepts scanning data in the w2CAD format. This is the data export format for the widely used <span style="color:#0000FF">Varian Eclipse Treatment Planning</span> system and it is expected most users of the tool have scanning software that will be able to export to this format. 

The tool also accepts scanning data in the proprietary ASCII export format used by OmniPro-Accept.

# Notes on Scan Export

* The coordinate system used in w2CAD is based on the IEC-61217 standard (Figure 2.1), where the crossline direction is X, the inline direction is Y, and the depth direction is Z. The MPPG #5 Profile Comparison Tool expects the measured data to have this orientation. 
* Note: DICOM uses a different coordinate system. This is taken into account by the tool.
* The units used in w2CAD for position are millimeters. The MPPG #5 Profile Comparison Tool expects measured data to be in units of millimeters. Data is converted to centimeters upon import.
* The MPPG #5 Profile Comparison Tool performs comparisons between measured and calculated data using a combination of one exported measurement file and one DICOM-RT DOSE file at a time. We recommend that each measurement file and DICOM-RT DOSE file contain data corresponding to a single beam. For the measured data export, all the inline, crossline, depth dose and diagonal profiles from a single beam can be exported into a single file.
* Make note of the scanning tank origin [the (0, 0, 0) location] used by your scanning system. This location will need to be reproduced in the treatment planning system.

<center>
![Figure 2.1: Coordinate system used for measured data (courtesy of OmniPro-Accept User's Guide Version 7.1a, IBA Dosimetry](https://github.com/Open-Source-Medical-Devices/MPPG/blob/master/wiki-images/2_Coordinates.png)
<br>Figure 2.1: Coordinate system used for measured data (courtesy of OmniPro-Accept User's Guide Version 7.1a, IBA Dosimetry
</center>

### Links
* [Home](Home)
* [Treatment Planning System Calculations](Treatment Planning System Calculations)
* [Use of the MPPG #5 Profile Comparison Tool](Use of the MPPG 5 Profile Comparison Tool)
* [About the MPPG #5 Profile Comparison Tool](About the MPPG 5 Profile Comparison Tool)