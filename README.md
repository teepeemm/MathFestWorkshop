# MathFestWorkshop

This repository will be for an 80 minute workshop at the 2027 MathFest conference in New Orleans (Aug 4-7) on the topic of creating accessible PDFs using LaTeX.
The workshop will have everyone compile the same collection of tex documents to show how everything works.

The proposal instructions are available from https://maa.org/event/mathfest/ at
https://maa.org/wp-content/uploads/2026/08/MAA-MathFest-Panel-Poster-Town-Hall-Workshop-Proposal-Instructions.pdf
on page 3.
[That page is also included in this repository.](Workshop-Proposal-Instructions.pdf) 
The requested information follows.
Numbered items indicate according to which of the mentioned approaches I end up using.

## Title: Creating accessible PDFs using LaTeX
(short title was same)

## Proposal:
<!-- Please detail how the program will function, any audience engagement planned, and how the program fits into any current trends in mathematics, mathematics education, or other themes. Including co-organizers or potential helpers in your proposal is recommended. -->
As of April 2027, the Department of Justice requires that all documents be accessible.
The conventional wisdom is that LaTeX does not satisfy this requirement, not recognizing that over the past few years LaTeX has gained the ability to create completely accessible documents by default.
Workshop participants will be directed to https://teepeemm.github.io/accessibility/, which will have directions for:
* creating an accessible PDF using LaTeX
* validating that a PDF is accessible
* creating an accessible PDF presentation using LaTeX
* satisfying accessibility checkers
* using a screen reader with an accessible PDF

We will work through various examples documents exploring those directions.

I will also be coordinating with members of the LaTeX project about which examples to use.

## Workshop structure:
<!-- Please provide a sense of how long participants are listening versus actively working versus working in groups or engaging in other interactive activities. -->

As detailed in the proposal, participants will be directed to work through several different example documents.
The vast majority of time will be participants creating and interacting with accessible documents on their own laptops.
Participants will listen to a screen reader reading an inaccessible PDF and an accessible PDF, which will only take a few minutes.
The remainder of the time will be compiling LaTeX documents and interacting with the results. 

## Main Takeaways

The ability to create accessible PDFs using LaTeX and to validate when that has occurred.
Knowing how to use a screen reader to interact with accessible documents.

## Full Description:
<!-- Please include a description of your session for potential attendees; this will be included in web and app listings. -->
The Department of Justice now requires that all documents be accessible.
We will work through instructions and various examples at https://teepeemm.github.io/accessibility/, exploring how to
* use up to date LaTeX to create accessible PDFs
* validate that a PDF is accessible
* use up to date LaTeX to create accessible PDF presentations
* satisfy accessibility checkers
* use a screen reader with an accessible PDF
* accessibly reproduce common LaTeX constructions using modern LaTeX

Attendees should have a laptop with an up to date LaTeX installation
(compile a document with body  
\IfFormatAtLeastF{\the\numexpr\number\year-1\relax-\number\month-\number\day}{not }{up to date}  
if you're not sure).
Optional suggested installations include https://verapdf.org/software (requires Java), https://pdfix.net (requires Java), https://www.foxit.com/pdf-reader/, and https://www.nvaccess.org/download (requires Windows).

## Short Listing/Abstract:
<!-- Please provide a 60-word session description that may be published in the chronological schedule and printed publications -->
The Department of Justice now requires that all documents be accessible.
This workshop will explore how to
* use up to date LaTeX to create accessible PDFs and PDF presentations,
* validate that a PDF is accessible,
* use a screen reader with an accessible PDF, and
* accessibly reproduce common LaTeX constructions using modern LaTeX

## Audio-Visual Requirements:
<!--
 The standard set-up for most session rooms is an LCD projector and screen; projectors will default to 16:9 aspect ratio unless otherwise specified.
Organizers of accepted sessions are expected to bring a presentation laptop and collect all session's presentation onto that device before the meeting.
All device connections are HDMI, and all presenters are encouraged to bring their own HDMI device adapter.
-->
A projector and screen as well as speakers to play audio from a laptop.

## Additional Notes:
<!--
In Additional Notes, please include any additional information that may be relevant to session selection.
This can include justification for why the session should be run and any other information you wish the committee to consider.
-->
I have thorough experience with the topic.
I have converted three textbooks to be accessible PDFs, and gave two presentations on accessible PDFs at the 2026 TUG conference.
The presentations resulted in two TUGboat articles and an additional case study article (coauthored with Frank Mittelbach of the LaTeX project) with the PDF Association.
I will also be attending the TUG 2027 conference in July to learn the latest accessibility features.
