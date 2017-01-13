## Description

The resource catalog provides a structured hierarchy of resources organized by language and project. Resources may be available in a number of different formats from [Resource Containers](http://resource-container.readthedocs.io/en/latest/index.html) which are highly structured translation modules, to binary outputs such as `pdf`.

The catalog is provided in `JSON` format.

> In the future this catalog may be updated to conform to [JSON LD](http://json-ld.org/) or [JSON API](http://jsonapi.org/).

## Guidelines

* All timestamps are numbers in the form `yyyymmddhhmmss`.
* The catalog will be available at https://api.door43.org/v3/catalog.json. Where v3 is the API version.
* Content linked to within the catalog will be available predominantly (though not exclusively) from https://cdn.door43.org.
* Keys must always be represented even when the value is optional. If the key is not needed/available the value may be empty.
* Values that indicate file size are given in bytes.

## Catalog Structure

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
            "license": "CC BY-SA 4.0",
            "source_translations": [
              {
                "language_slug": "en",
                "resource_slug": "en-asv",
                "version": "1901"
              }
            ],
            "version": "7"
          },
          "formats": [
            {
              "mime_type_version": "2.4",
              "mime_type": "text/zip; content=usfm",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip",
              "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-usfm.zip.sig"
            },
            {
              "mime_type_version": "0.1",
              "mime_type": "application/zip; rc-type=audio rc-content=mp3",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-rc-audio.zip",
              "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-rc-audio.zip.sig"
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
              "checks_performed": [
                "keyword",
                "metaphor"
              ],
              "chunks_url": "https://cdn.door43.org/bible/gen/v3/chunks.json",
              "formats": [
                {
                  "mime_type_version": "2.4",
                  "mime_type": "text/usfm",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.usfm",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen.usfm.sig"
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
                  "mime_type": "application/zip; rc-type=book rc-content=usfm",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-gen-rc.zip.sig"
                },
                {
                  "mime_type_version": "0.1",
                  "mime_type": "application/zip; rc-type=audio rc-content=mp3",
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
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo.usfm.sig"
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
                  "mime_type": "application/zip; rc-type=book rc-content=usfm",
                  "modified_at": 20151222120130,
                  "size": 2171200,
                  "url": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip",
                  "sig": "https://cdn.door43.org/en/ulb/v7/en-ulb-exo-rc.zip.sig"
                }
              ]
            }
          ]
        },
        {
          "slug": "en-obs",
          "name": "Open Bible Stories",
          "icon": "https://cdn.door43.org/en/obs/v4/icon.jpg",
          "status": {
            "translate_mode": "all",
            "checking_entity": [
              "Distant Shores Media",
              "Wycliffe Associates"
            ],
            "checking_level": "3",
            "comments": "Original source text. All images used in Open Bible Stories are a revision of Bible Images from Sweet Publishing (by Sweet Publishing made available under a CC BY-SA 3.0 license) revised by Distant Shores Media, Wycliffe Associates, and the Door43 World Missions Community made available under a CC BY-SA 4.0 license.",
            "contributors": [
              "Text: Distant Shores Media",
              "Audio: Narrator: Steve Lossing, Checker: Brad Harrington, Engineer: Brad Harrington"
            ],
            "pub_date": "2015-08-26",
            "license": "CC BY-SA 4.0",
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
              "mime_type": "application/zip; rc-type=book rc-content=usfm",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-rc.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-rc.zip.sig"
            },
            {
              "mime_type_version": "0.1",
              "mime_type": "application/zip; rc-type=video rc-content=mp4",
              "modified_at": 20151222120130,
              "size": 21712000,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-rc-video.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-rc-video.zip.sig"
            },
            {
              "mime_type_version": "0.1",
              "mime_type": "application/zip; rc-type=audio rc-content=mp3",
              "modified_at": 20151222120130,
              "size": 2171200,
              "url": "https://cdn.door43.org/en/obs/v4/en-obs-rc-audio.zip",
              "sig": "https://cdn.door43.org/en/obs/v4/en-obs-rc-audio.zip.sig"
            }
          ]
        },
        {
          "slug": "en-tn",
          "name": "translationNotes",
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
            "license": "CC BY-SA 4.0",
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
              "mime_type": "application/zip; rc-type=help rc-content=markdown",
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
            "license": "CC BY-SA 4.0",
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
              "mime_type": "application/zip; rc-type=dict rc-content=markdown",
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

## Catalog Definitions

Much of the catalog should be self explanatory. Below are further details about less obvious terms.

* `slug` cannot have underscores, see [resource container slug spec](http://resource-container.readthedocs.io/en/latest/structure.html#slug) for more information.

* `languages` → `resources` → `status` → `translate_mode` indicates how/if the resource is translatable. 
 * `all`: the resource is always translatable.
 * `gl`: the resource is only translatable when gateway language mode is activated within an app.
 * `none`: the resource is never translatable.

* `languages` → `resources` → `projects` → `categories` indicates the hierarchy under which the project is to be displayed. For example: the project `gen` would be nested under the `bible-ot` category when viewed in an application. Localized titles for each category are available in `languages` → `catalogs`.

* The `formats` array provides links to the content in various media types.
  * The `mime_type` field indicates the type of content that is available.  The most likely mime types to occur are USFM, PDF, and Zip.  The `application/zip; rc-type=book rc-content=usfm` formats are resource containers which will most often be used by translation apps such as [translationStudio](http://ufw.io/ts).
    * `rc-type` give the type of resource container represented.
    * `rc-content` gives the text format of translated content in the resource container.
  * `rc_type` in the array indicates the type of resource container represented. See [Resource Container Types](http://resource-container.readthedocs.io/en/latest/resource_types.html) for more information.

* `catalogs`: provides links to other supporting content.

* version numbers in the urls such as `v7` indicate the version of the resource or asset. This is not the same as the api version seen in the catalog url.

* `languages` → `resources` → `projects` → `chunks_url`: provides a catalog that maps divisions in the text with various versification systems. See [API v3 Chunk Markers](https://github.com/unfoldingWord-dev/door43.org/wiki/API-v3-Chunk-Markers) for more information.

* `languages` → `versification_labels`: provides human readable labels to the different versification systems available in the catalog. These labels may be used, for example, when a user imports raw content such as USFM and are given the opportunity to select the appropriate versification system.


## Translating

When used by a translation application the `application/zip+rc` format will most often be used as the source translation. Other formats may also be used.

## Consuming
When used by a consuming application (a read only application) any format may be used.