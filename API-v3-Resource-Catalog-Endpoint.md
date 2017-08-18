# Moved to http://api-info.readthedocs.io/en/latest/door43.html


# Historical Information Below

## Description

The resource catalog provides a structured hierarchy of resources organized by language and project. Resources may be available in a number of different formats from [Resource Containers](http://resource-container.readthedocs.io/en/v0.2/) which are highly structured translation modules, to binary outputs such as `pdf`.

The catalog is provided in `JSON` format.

> In the future this catalog may be updated to conform to [JSON LD](http://json-ld.org/) or [JSON API](http://jsonapi.org/).

## Guidelines

* All timestamps follow the encoding scheme defined in the [W3CDTF profile of ISO 8601](https://www.w3.org/TR/NOTE-datetime).
* The catalog will be available at https://api.door43.org/v3/catalog.json. Where v3 is the API version.
* Content linked to within the catalog will be available predominantly (though not exclusively) from https://cdn.door43.org.
* Keys must always be represented even when the value is optional. If the key is not needed/available the value may be empty.
* Values that indicate file size are given in bytes.

## Catalog Structure

The following is an example JSON catalog endpoint and is the **in-progress** reference guide.

```json
{
  "languages": [
    {
      "identifier": "en",
      "title": "English",
      "direction": "ltr",
      "resources": [
        {
          "identifier": "ulb",
          "title": "Unlocked Literal Bible",
          "source": [
            {
              "language": "en",
              "identifier": "asv",
              "version": "1901"
            }
          ],
          "rights": "CC BY-SA 4.0",
          "checking": {
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3"
          },
          "comment": "",
          "contributor": [
            "Wycliffe Associates"
          ],
          "creator": "Wycliffe Associates",
          "description": "",
          "relation": [
            "en/udb",
            "en/tn",
            "en/tq",
            "en/tw"
          ],
          "publisher": "Door43",
          "issued": "2016-10-03",
          "modified": "2016-10-03",
          "version": "7",
          "formats": [
            {
              "format": "application/zip; content=text/usfm",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip",
              "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip.sig"
            },
            {
              "format": "application/zip; type=audio content=audio/mp3 conformsto=rc0.2",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-rc-audio.zip",
              "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-rc-audio.zip.sig"
            }
          ],
          "projects": [
            {
              "identifier": "gen",
              "title": "Genesis",
              "sort": 1,
              "categories": [
                "bible-ot"
              ],
              "chunks_url": "https://cdn.door43.org/bible/gen/v3/chunks.json",
              "formats": [
                {
                  "format": "text/usfm",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.usfm",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.usfm.sig"
                },
                {
                  "format": "application/pdf",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.pdf",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.pdf.sig"
                },
                {
                  "format": "application/zip; type=book content=text/usfm conformsto=rc0.2",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip.sig"
                },
                {
                  "format": "application/zip; type=audio content=audio/mp3 conformsto=rc0.2",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-audio.zip",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-audio.zip.sig"
                }
              ]
            },
            {
              "identifier": "exo",
              "title": "Exodus",
              "sort": 1,
              "categories": [
                "bible-ot"
              ],
              "chunks_url": "https://cdn.door43.org/bible/exo/v3/chunks.json",
              "formats": [
                {
                  "format": "text/usfm",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.usfm",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.usfm.sig"
                },
                {
                  "format": "application/pdf",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.pdf",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.pdf.sig"
                },
                {
                  "format": "application/zip; type=book content=text/usfm conformsto=rc0.2",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip",
                  "signature": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip.sig"
                }
              ]
            }
          ]
        },
        {
          "identifier": "obs",
          "title": "Open Bible Stories",
          "source": [
            {
              "language": "en",
              "identifier": "obs",
              "version": "4"
            }
          ],
          "rights": "CC BY-SA 4.0",
          "creator": "Wycliffe Associates",
          "contributor": [
            "Text: Distant Shores Media",
            "Audio: Narrator: Steve Lossing, Checker: Brad Harrington, Engineer: Brad Harrington"
          ],
          "relation": [
            "en/obs-tn",
            "en/obs-tq",
            "en/tw"
          ],
          "publisher": "Door43",
          "issued": "2015-08-26",
          "modified": "2015-08-26",
          "version": "4",
          "checking": {
            "checking_entity": [
              "Distant Shores Media",
              "Wycliffe Associates"
            ],
            "checking_level": "3"
          },
          "comment": "",
          "description": "An unrestricted visual mini-Bible in any language",
          "projects": [
            {
              "identifier": "obs",
              "title": "Open Bible Stories",
              "sort": 0,
              "categories": [],
              "chunks_url": "",
              "formats": [
                {
                  "format": "application/pdf",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "quality": "",
                  "url": "https://cdn.door43.org/en/obs/v4/media/pdf/v1/obs.pdf",
                  "signature": "https://cdn.door43.org/en/obs/v4/media/pdf/v1/obs.pdf.sig"
                },
                {
                  "format": "application/zip; type=book content=text/usfm conformsto=rc0.2",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "quality": "",
                  "url": "https://cdn.door43.org/en/obs/v4/obs.zip",
                  "signature": "https://cdn.door43.org/en/obs/v4/obs.zip.sig"
                },
                {
                  "format": "application/zip; content=video/mp4",
                  "modified": "2016-10-03",
                  "size": 21712000,
                  "quality": "360p",
                  "contributor": [],
                  "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs.zip",
                  "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs.zip.sig",
                  "chapters": [
                    {
                      "size": 2171200,
                      "length": 268,
                      "modified": "2016-10-03",
                      "identifier": "01",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs_01_360p.mp4",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs_01_360p.mp4.sig"
                    },
                    {
                      "size": 1731899,
                      "length": 214,
                      "modified": "2016-10-03",
                      "identifier": "02",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs_02_360p.mp4",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/360p/obs_02_360p.mp4.sig"
                    }
                  ]
                },
                {
                  "format": "application/zip; content=video/mp4",
                  "modified": "2016-10-03",
                  "size": 21712000,
                  "quality": "720p",
                  "contributor": [],
                  "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs.zip",
                  "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs.zip.sig",
                  "chapters": [
                    {
                      "size": 2171200,
                      "length": 268,
                      "modified": "2016-10-03",
                      "identifier": "01",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs_01_720p.mp4",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs_01_720p.mp4.sig"
                    },
                    {
                      "size": 1731899,
                      "length": 214,
                      "modified": "2016-10-03",
                      "identifier": "02",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs_02_720p.mp4",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp4/v1/720p/obs_02_720p.mp4.sig"
                    }
                  ]
                },
                {
                  "format": "application/zip; content=audio/mp3",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "quality": "32kbps",
                  "contributor": [
                      "Narrator: Steve Lossing",
                      "Checker: Brad Harrington",
                      "Engineer: Brad Harrington",
                  ],
                  "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs.zip",
                  "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs.zip.sig",
                  "chapters": [
                    {
                      "size": 2171200,
                      "length": 268,
                      "modified": "2016-10-03",
                      "identifier": "01",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs_01_32kbps.mp3",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs_01_32kbps.mp3.sig"
                    },
                    {
                      "size": 1731899,
                      "length": 214,
                      "modified": "2016-10-03",
                      "identifier": "02",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs_02_32kbps.mp3",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/32kbps/obs_02_32kbps.mp3.sig"
                    }
                  ]
                },
                {
                  "format": "application/zip; content=audio/mp3",
                  "modified": "2016-10-03",
                  "size": 2171200,
                  "quality": "64kbps",
                  "contributor": [
                      "Narrator: Steve Lossing",
                      "Checker: Brad Harrington",
                      "Engineer: Brad Harrington",
                  ],
                  "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs.zip",
                  "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs.zip.sig",
                  "chapters": [
                    {
                      "size": 2171200,
                      "length": 268,
                      "modified": "2016-10-03",
                      "identifier": "01",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs_01_64kbps.mp3",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs_01_64kbps.mp3.sig"
                    },
                    {
                      "size": 1731899,
                      "length": 214,
                      "modified": "2016-10-03",
                      "identifier": "02",
                      "url": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs_02_64kbps.mp3",
                      "signature": "https://cdn.door43.org/en/obs/v4/media/mp3/v1/64kbps/obs_02_64kbps.mp3.sig"
                    }
                  ]
                }
              ]
            }
          ]
        },
        {
          "identifier": "tn",
          "title": "translationNotes",
          "source": [
            {
              "language": "en",
              "identifier": "tn",
              "version": "4"
            }
          ],
          "rights": "CC BY-SA 4.0",
          "creator": "Wycliffe Associates",
          "contributor": [
            "Wycliffe Associates"
          ],
          "relation": [
            "en/ulb",
            "en/udb"
          ],
          "publisher": "Door43",
          "issued": "2015-12-17",
          "modified": "2015-12-17",
          "version": "4",
          "checking": {
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3"
          },
          "comment": "",
          "description": "",
          "formats": [
            {
              "format": "application/pdf",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tn/v4/en-tn.pdf",
              "signature": "https://cdn.door43.org/en/tn/v4/en-tn.pdf.sig"
            },
            {
              "format": "application/zip; type=help content=text/markdown conformsto=rc0.2",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tn/v4/en-tn-rc.zip",
              "signature": "https://cdn.door43.org/en/tn/v4/en-tn-rc.zip.sig"
            }
          ]
        },
        {
          "identifier": "obs-tn",
          "title": "translationNotes",
          "source": [
            {
              "language": "en",
              "identifier": "obs-tn",
              "version": "4"
            }
          ],
          "rights": "CC BY-SA 4.0",
          "creator": "Wycliffe Associates",
          "contributor": [
            "Wycliffe Associates"
          ],
          "relation": [
            "en/obs"
          ],
          "publisher": "Door43",
          "issued": "2015-12-17",
          "modified": "2015-12-17",
          "version": "4",
          "checking": {
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3"
          },
          "comment": "",
          "description": "",
          "formats": [
            {
              "format": "application/pdf",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs-tn/v4/en-obs-tn.pdf",
              "signature": "https://cdn.door43.org/en/obs-tn/v4/en-obs-tn.pdf.sig"
            },
            {
              "format": "application/zip; type=help content=text/markdown conformsto=rc0.2",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs-tn/v4/en-obs-tn-rc.zip",
              "signature": "https://cdn.door43.org/en/obs-tn/v4/en-obs-tn-rc.zip.sig"
            }
          ]
        },
        {
          "identifier": "tw",
          "title": "translationWords",
          "source": [
            {
              "language": "en",
              "identifier": "tw",
              "version": "4"
            }
          ],
          "rights": "CC BY-SA 4.0",
          "creator": "Wycliffe Associates",
          "contributor": [
            "Wycliffe Associates"
          ],
          "relation": [
            "en/ulb",
            "en/udb",
            "en/obs"
          ],
          "publisher": "Door43",
          "issued": "2015-12-17",
          "modified": "2015-12-17",
          "version": "4",
          "checking": {
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3"
          },
          "comment": "",
          "description": "",
          "formats": [
            {
              "format": "application/pdf",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tw/v4/en-tw.pdf",
              "signature": "https://cdn.door43.org/en/tw/v4/en-tw.pdf.sig"
            },
            {
              "format": "application/zip; type=dict content=text/markdown conformsto=rc0.2",
              "modified": "2016-10-03",
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tw/v4/en-tw-rc.zip",
              "signature": "https://cdn.door43.org/en/tw/v4/en-tw-rc.zip.sig"
            }
          ]
        }
      ],
      "category_labels": {
        "ta": "translationAcademy",
        "bible-ot": "Bible: OT",
        "bible-nt": "Bible: NT"
      },
      "check_labels": {
        "keyword": "Keyword",
        "metaphor": "Metaphor"
      },
      "versification_labels": {
        "kjv": "King James Version",
        "mt": "Masoretic Text (Hebrew Bible)"
      }
    }
  ],
  "catalogs": [
    {
      "identifier": "langnames",
      "modified": "2016-10-03",
      "url": "https://td.unfoldingword.org/api/exports/langnames.json"
    },
    {
      "identifier": "temp-langnames",
      "modified": "2016-10-03",
      "url": "https://td.unfoldingword.org/api/templanguages/"
    },
    {
      "identifier": "approved-temp-langnames",
      "modified": "2016-10-03",
      "url": "https://td.unfoldingword.org/api/templanguages/assignment/changed/"
    },
    {
      "identifier": "new-language-questions",
      "modified": "2016-10-03",
      "url": "https://td.unfoldingword.org/api/questionnaire/"
    }
  ]
}
```

## Catalog Definitions

Much of the catalog should be self explanatory. Below are further details about less obvious terms.

* `identifiers` must be composed of lowercase alphanumeric characters and hyphens. Additionally: the first character must be a letter and the last character must **not** be a hyphen.

* `languages` → `resources` → `projects` → `categories` indicates the hierarchy under which the project is to be displayed. For example: the project `gen` would be nested under the `bible-ot` category when viewed in an application. Localized titles for each category are available in `languages` → `category_labels`.

* `languages` → `resources` [→ `projects`] → `formats` provides links to content in various media types. Formats may be presented at the `resource` level when containing content for all projects or the `project` level when containing a single project.
  * The `format` field indicates the type of content that is available for download. This is most commonly a zip archive with additional flags indicating the type of content within the archive:
    * `type` this flag indicates the type of [Resource Container](http://resource-container.readthedocs.io/en/v0.2/container_types.html) (RC) represented. RCs are most often used by translation apps such as [translationStudio](http://ufw.io/ts).
    * `content` this flag gives the format of the content inside the RC.
    * `conformsto` this flag gives the version of the RC specification this RC is built on.

* `catalogs`: provides links to other supporting content.

* version numbers in the urls such as `v7` indicate the version of the resource or asset. This is not the same as the api version seen in the catalog url.

* `languages` → `resources` → `projects` → `chunks_url`: provides a catalog that maps divisions in the text with various versification systems. See [API v3 Chunk Markers](https://github.com/unfoldingWord-dev/door43.org/wiki/API-v3-Chunk-Markers) for more information.

* `languages` → `versification_labels`: provides human readable labels to the different versification systems available in the catalog. These labels may be used, for example, when a user imports raw content such as USFM and are given the opportunity to select the appropriate versification system.

* `languages` → `resources` → `modified`: gives the date the resource was last modified according to the translator.

* \* → `formats` → `modified`: gives the date of the most recent commit in [DCS](https://git.door43.org/).
* \* → `formats` → `quality`: if appropriate this specifies the quality of the media such as bitrate or dpi.
* \* → `formats` → `chapters`: lists additional files for download broken up by chapter.
* \* → `formats` → `chapters` → `length`: if applicable, the length of the media file in seconds.
* \* → `formats` → `chapters` → `identifier`: the chapter identifier.


## Translating

Translation applications will usually use RC formats (e.g. `application/zip; type=bundle content=text/usfm conformsto=rc2.0`). Other formats may also be used.

## Consuming
A consuming application (a read only application) may use any format.