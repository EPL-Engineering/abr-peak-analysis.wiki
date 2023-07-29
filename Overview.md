# Overview

# Overview

&nbsp;

## Introduction

This program is designed to facilitate the identification of threshold, P1-5 and N1-5 in an ABR waveform series and export this data.&nbsp; The default input/output formats used by the program are designed to work with the custom ABR file format used by Eaton Peabody Laboratory.&nbsp; It is relatively straightforward to write your own import and export module if needed.&nbsp; Refer to the peakio.py file for documentation of what is required.

&nbsp;

## Loading Data

Data can be loaded by opening a file directly, dragging it from the sidebar, or dragging its icon from the desktop.&nbsp; If you want to invert the waveform polarity, hold down \<em\>control\</em\> while dragging the file.

&nbsp;

## Analysis

On load each waveform is bandpass filtered from 200 to 10,000 Hz to remove baseline shift as well as high frequency noise that interferes with the peak detection algorithm.&nbsp; To minimize phase shift, a first order butterworth filter is used to forward and reverse filter the waveform.&nbsp; An initial estimate of P1-5 is computed and presented for correction.&nbsp; It is recommended that you correct the location of P1-5 to your satisfaction before computing N1-5 as the algorithm relies on knowledge of P1-5 to produce the best possible estimate for N1-5.&nbsp; Even if you don't use this program to save threshold, it is important to specify it so that sub-threshold data is marked appropriately in the output file.

&nbsp;

## Saving

Aside from bandpass filtering the raw data provided by the import module, no other pre or post-processing is done on the data.&nbsp; Current amplitude and latency of each point is saved, however, if the point is subthreshold (or if no threshold is provided), the latency is reported as a negative number.

&nbsp;


***
_Created with the Personal Edition of HelpNDoc: [Bring your WinHelp HLP help files into the present with HelpNDoc's easy CHM conversion](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-hlp-winhelp-help-file-to-a-chm-html-help-help-file/>)_
