#Description
The resource catalog provides a structured hierarchy of resources organized by languge and project. Resources may be available in a number of different formats from [Resource Containers](http://resource-container.readthedocs.io/en/latest/index.html) which are highly structured translation modules, to binary outputs such as `pdf`.

The catalog current provided in `JSON` format.

> In the future this catalog may be updated to conform to [JSON LD](http://json-ld.org/) or [JSON API](http://jsonapi.org/).

##Guidelines
* All timestamps are numbers in the form `yyyymmddhhmmss`.
* The catalog will be available at https://cdn.door43.org/v3/catalog.json. Where v3 is the api version.
* Content linked to from within the catalog will be available on https://cdn.door43.org.

#Content

The following is an example JSON catalog endpoint and is the **in-progress** reference guide.

```
{
  "languages": [
    {
      "slug": "en",
      "name": "English",
      "dir": "ltr",
      "resources": [
        {
          "slug": "en-ulb",
          "name": "Unlocked Literal Bible",
          "icon": "https://cdn.door43.org/en/ulb/v7/icon.jpg",
          "status": {
            "translate_mode": "all",
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3",
            "comments": "",
            "contributors": [
              "Wycliffe Associates"
            ],
            "pub_date": "2016-10-03",
            "license": "CC BY-SA",
            "checks_performed": [
              "keyword",
              "metaphor",
              "etc..."
            ],
            "source_translations": [
              {
                "language_slug": "en",
                "resource_slug": "en-ulb",
                "version": "7"
              }
            ],
            "version": "7"
          },
          "formats": [
            {
              "mime_type_version": "2.4",
              "mime_type": "text/zip+usfm",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip",
              "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip.sig"
            },
            {
              "mime_type_version": "3",
              "mime_type": "text/zip+mp3",
              "bitrate": "64",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-mp3-64kbps.zip",
              "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-mp3-64kbps.zip.sig"
            },
            {
              "mime_type_version": "3",
              "mime_type": "text/zip+mp3",
              "bitrate": "32",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-mp3-32kbps.zip",
              "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-mp3-32kbps.zip.sig"
            }
          ],
          "projects": [
            {
              "name": "Genesis",
              "desc": "",
              "slug": "gen",
              "sort": 1,
              "categories": [
                "bible-ot"
              ],
              "chunks_url": "https://cdn.door43.org/bible/gen/v3/chunks.json",
              "formats": [
                {
                  "mime_type_version": "2.4",
                  "mime_type": "text/usfm",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.usfm",
                  "sig": ""
                },
                {
                  "mime_type_version": "1.7",
                  "mime_type": "application/pdf",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.pdf",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.pdf.sig"
                },
                {
                  "mime_type_version": "0.1",
                  "mime_type": "application/zip+rc",
                  "rc_type": "book",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip.sig"
                },
                {
                  "mime_type_version": "0.1",
                  "mime_type": "application/zip+rc",
                  "rc_type": "video",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-video.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-video.zip.sig"
                },
                {
                  "mime_type_version": "0.1",
                  "mime_type": "application/zip+rc",
                  "rc_type": "audio",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-audio.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc-audio.zip.sig"
                }
              ]
            },
            {
              "name": "Exodus",
              "desc": "",
              "slug": "exo",
              "icon": "https://cdn.door43.org/en/ulb/v7/exo/icon.jpg",
              "sort": 1,
              "categories": [
                "bible-ot"
              ],
              "chunks_url": "https://cdn.door43.org/bible/exo/v3/chunks.json",
              "formats": [
                {
                  "mime_type_version": "2.4",
                  "mime_type": "text/usfm",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.usfm",
                  "sig": ""
                },
                {
                  "mime_type_version": "1.7",
                  "mime_type": "application/pdf",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.pdf",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.pdf.sig"
                },
                {
                  "mime_type_version": "0.1",
                  "mime_type": "application/zip+rc",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip.sig"
                },
                {
                  "mime_type_version": "3",
                  "mime_type": "audio/mpeg",
                  "bitrate": "32kbps",
                  "length": 203085,
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.mp3",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.mp3.sig"
                }
              ]
            }
          ]
        },
        {
          "slug": "en-obs",
          "name": "Open Bible Stories",
          "type": "book",
          "icon": "https://cdn.door43.org/en/obs/v4/icon.jpg",
          "status": {
            "translate_mode": "all",
            "checking_entity": [
              "Distant Shores Media",
              "Wycliffe Associates"
            ],
            "checking_level": "3",
            "comments": "Original source text.",
            "contributors": [
              "Text: Distant Shores Media",
              "Audio: Narrator: Steve Lossing, Checker: Brad Harrington, Engineer: Brad Harrington"
            ],
            "pub_date": "2015-08-26",
            "license": "CC BY-SA",
            "checks_performed": [],
            "source_translations": [
              {
                "language_slug": "en",
                "resource_slug": "en-obs",
                "version": "4"
              }
            ],
            "version": "4"
          },
          "formats": [
            {
              "package_version": "1.7",
              "mime_type": "application/pdf",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-v4.pdf",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-v4.pdf.sig"
            },
            {
              "package_version": "0.1",
              "mime_type": "application/zip+rc",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-rc.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-rc.zip.sig"
            },
            {
              "mime_type_version": "3",
              "mime_type": "application/zip+rc+audio",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-rc-audio.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-rc-audio.zip.sig"
            },
            {
              "mime_type_version": "3",
              "mime_type": "application/zip+mp3",
              "bitrate": "32",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-mp3-32kbps.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-mp3-32kbps.zip.sig"
            }
          ]
        },
        {
          "slug": "en-tn",
          "name": "translationNotes",
          "type": "help",
          "icon": "https://cdn.door43.org/en/tn/v4/icon.jpg",
          "status": {
            "translate_mode": "gl",
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3",
            "comments": "",
            "contributors": [
              "Wycliffe Associates"
            ],
            "pub_date": "2015-12-17",
            "license": "CC BY-SA",
            "checks_performed": [],
            "source_translations": [
              {
                "language_slug": "en",
                "resource_slug": "en-tn",
                "version": "4"
              }
            ],
            "version": "4"
          },
          "formats": [
            {
              "package_version": "1.7",
              "mime_type": "application/pdf",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tn/v4/en-tn.pdf",
              "sig": "https://cdn.door43.org/en/tn/v4/en-tn.pdf.sig"
            },
            {
              "package_version": "0.1",
              "mime_type": "application/zip+rc",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tn/v4/en-tn-rc.zip",
              "sig": "https://cdn.door43.org/en/tn/v4/en-tn-rc.zip.sig"
            }
          ]
        },
        {
          "slug": "en-tw",
          "name": "translationWords",
          "type": "dict",
          "icon": "https://cdn.door43.org/en/tw/v4/icon.jpg",
          "status": {
            "translate_mode": "gl",
            "checking_entity": [
              "Wycliffe Associates"
            ],
            "checking_level": "3",
            "comments": "",
            "contributors": [
              "Wycliffe Associates"
            ],
            "pub_date": "2015-12-17",
            "license": "CC BY-SA",
            "checks_performed": [],
            "source_translations": [
              {
                "language_slug": "en",
                "resource_slug": "en-tw",
                "version": "4"
              }
            ],
            "version": "4"
          },
          "formats": [
            {
              "package_version": "1.7",
              "mime_type": "application/pdf",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tw/v4/en-tw.pdf",
              "sig": "https://cdn.door43.org/en/tw/v4/en-tw.pdf.sig"
            },
            {
              "package_version": "0.1",
              "mime_type": "application/zip+rc",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/tw/v4/en-tw-rc.zip",
              "sig": "https://cdn.door43.org/en/tw/v4/en-tw-rc.zip.sig"
            }
          ]
        }
      ],
      "check_labels": {
        "keyword": "Keyword",
        "metaphor": "Metaphor"
      },
      "category_labels": {
        "ta": "translationAcademy",
        "bible-ot": "Bible: OT",
        "bible-nt": "Bible: NT"
      },
      "versification_labels": {
        "kjv": "King James Version",
        "mt": "Masoretic Text (Hebrew Bible)"
      }
    }
  ],
  "catalogs": [
    {
      "slug": "langnames",
      "modified_at": 20151222120130,
      "url": "https://cdn.door43.org/lang/v2/langnames.json"
    },
    {
      "slug": "new-language-questions",
      "modified_at": 20151222120130,
      "url": "http://td.unfoldingword.org/api/questionnaire/"
    }
  ]
}
```

##Definitions
Most of the catalog should be self explanatory. Below are further details about less obvious terms.

* `languages > projects > categories`: indicates the hierarchy under which the project is to be displayed. For example: the project `gen` would be nested under the `bible-ot` category when viewed in an application. Localized titles for each category are available in `languages > catalogs`.

* `languages > projects > resources > type`: indicates the type of resource represented. See [Resource Containers](http://resource-container.readthedocs.io/en/latest/index.html) for more information about resource types.

* `languages > projects > resources > formats`: provides links to the resource content in a number of different formats.
 * The `mime_type` field indicates the type of content that is available. In particular, the `application/ts` formats are resource containers which will most often be used by translation apps such as translationStudio. The `[+suffix]` indicates the type of resource container being used. See [Resource Containers](http://resource-container.readthedocs.io/en/latest/index.html) for more information.

* `languages > projects > resources > status > translate_mode`: indicates how/if the resource is translatable. 
 * `all`: the resource is always translatable.
 * `gl`: the resource is only translatable when gateway language mode is activated within the app.
 * `none`: the resource is never translatable.

* `catalogs`: provides links to other supporting content.

* version numbers in the urls such as `v3` indicate the version of the resource or asset. This is not the same as the api version seen in the catalog url. Resources and assets may be updated freely so long as they are organized under the correct version directory. In this way older catalogs will continue to function properly off of the old resources and assets while not inhibiting new versions of the catalog.

* `languages > projects > chunks_url`: provides a catalog of versification system defined chunks used in splitting a book. See [Chunk Markers](http://discourse.door43.org/t/chunk-markers/87) for more information.

* `languages > versification_labels`: provides human readable labels to the different versification systems available in the catalog. These labels may be used, for example, when a user imports raw content such as usfm and are given the opportunity to select the appropriate versification system.

* slug cannot have underscores, see resource container spec thingy

#Usages

##Translating
When used by a translation application the `application/x.res-container` format will most often be used as the source translation. Other formats may also be used.

##Consuming
When used by a consuming application (a read only application) any format may be used.