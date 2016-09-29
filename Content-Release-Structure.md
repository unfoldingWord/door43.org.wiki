Document Status: [Draft|**Proposal**|Accepted]

This document is intended to provide a Content Release Structure checklist so that all of the source content that we are creating has the same information in each release.  Note that this applies primarily to the content we are creating, such as ULB, tN, tW, etc.

## Components of Release

At a high level, every piece of source content that we release needs to have the following:

* A release announcement
* A version number clearly identified and follows our [versioning](https://unfoldingword.org/versioning/).  Essentially, version number should be an **integer**.
* Links to the latest PDF
* Links to the latest HTML
* Links to the latest Source
* Links to a changelog

## Implementation

The above components shall be implemented first and foremost by a Gogs or Github release, which requires using a git tag to identify a commit as a specific version.  [Version 4 of the ULB](https://github.com/unfoldingWord/ulb-en/releases/tag/v4) is an example that does the following:

* Release Announcement satisfied via Github release entry
* Git tag is `v4`
* Subject denotes "Version 4"
* PDFs are linked to on the https://unfoldingword.org/ulb/ page
* HTML is linked to on bible.unfoldingword.org
* Source text is included in the Github release
* There is a link to a changelog that compares `v3` with `v4`
* [Public webpage](https://unfoldingword.org/ulb/) links to the [Github releases for the project](https://github.com/unfoldingWord/ulb-en/releases)

Once we implement [Integrate with Gogs Tags/Releases](https://github.com/unfoldingWord-dev/door43.org/issues/33) into the Door43 website, much of the public facing items may be automatically taken care of in a more user friendly manner.

## Relevant Content

The list of content that the above applies to is *anything we create and release*, as of the writing that includes all of the following:

* OBS - Open Bible Stories
* ULB - Unlocked Literal Bible
* UDB - Unlocked Dynamic Bible
* tN - translationNotes for the Bible
* tN OBS - translationNotes for OBS
* tQ - translationQuestions for the Bible
* tQ OBS - translationQuestions for OBS
* tW - translationWords for the Bible
* tA - translationAcademy
* UBC - Unlocked Bible Commentary
* UBN - Unlocked Bible Notes
* UGNT - Unlocked Greek NT
* UHB - Unlocked Hebrew Bible
* UGL - Unlocked Greek Lexicon
* UHAL - Unlocked Hebrew & Aramaic Lexicon
* UGG - Unlocked Greek Grammar
* UHG - Unlocked Hebrew Grammar
* UAG - Unlocked Aramaic Grammar 
