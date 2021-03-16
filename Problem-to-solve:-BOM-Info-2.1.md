## Background

The user often needs actionable data when researching the following during BOM analysis. 
Using CQ tools, we can provide the data; 

However, it can't make alerts to the user when actions are needed. Competitor, [Luminovo](https://luminovo.ai/) AI's UX is magical - the user knew where data was pulled, if incomplete records were filled in, and highlighted to the user where the action was needed. 

* [Lifecycle](Lifecycle of BoM) stage: after ["Scrub BoM"](Scrub BoM) runs, how do we flag problem parts to the customer?
* Description: if there is no description, can the user update the column with the data pulled? Or Can I compare what was loaded with my BOM to what the suppliers returned? 
* MPN Suggestions: after running suggest MPN, which lines have MPNs told? 
* New problem - filling in the MFGR when not provided by their end customer. 
* Solutions: Using the data available, CQ need to create a similar feeling of magic

Highlight lines in orange where the lifecycle status is an issue
Highlight text in green where we pull in data - i.e., when MFGR is blank initially and using the tools in CQ, we supplied a missing record. 
Add an icon indicating where MPNs are suggested.
Allow the user to compare web description vs. imported description.