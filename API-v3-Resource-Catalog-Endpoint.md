#Description
The resource catalog provides a structured hierarchy of resources organized by languge and project. Resources may be available in a number of different formats from [Resource Containers](http://discourse.door43.org/t/resource-containers/53) which are highly structured translation modules, to binary outputs such as `pdf`.

The catalog current provided in `JSON` format.

> In the future this catalog may be updated to conform to [JSON LD](http://json-ld.org/) or [JSON API](http://jsonapi.org/).

##Guidelines
* All timestamps are numbers in the form `yyyymmddhhmmss`.
* The catalog will be available at https://cdn.door43.org/v3/catalog.json. Where v3 is the api version.
* Content linked to from within the catalog will be available on https://cdn.door43.org.

#Content

You can edit the current draft is at  http://jsoneditoronline.org/?id=23c65f3e7f5150fe5d23171a0dc4f63c. The old draft is available [here](http://www.jsoneditoronline.org/?id=b6377dd0ce7f9a0fd7cffd1babb7deab).

```
{
  "languages": [
    {
      "slug": "en",
      "name": "English",
      "dir": "ltr",
      "projects": [
        {
          "name": "Genesis",
          "desc": "",
          "slug": "gen",
          "icon": "https://cdn.door43.org/en/gen/v3/icon.jpg",
          "sort": 1,
          "categories": [
            "bible-ot"
          ],
          "chunks_url": "https://cdn.door43.org/bible/gen/v3/chunks.json",
          "resources": [
            {
              "slug": "ulb",
              "name": "Unlocked Literal Bible",
              "type": "book",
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
                "pub_date": "2015-12-17",
                "license": "CC BY-SA",
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "ulb",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "2.4",
                  "mime_type": "text/usfm",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.usfm",
                  "sig": "https://cdn.door43.org/en/gen/v3/ulb.usfm.sig"
                },
                {
                  "package_version": "2.1.1",
                  "mime_type": "text/osis",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.osis",
                  "sig": "https://cdn.door43.org/en/gen/v3/ulb.osis.sig"
                },
                {
                  "package_version": "1.7",
                  "mime_type": "application/pdf",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.pdf",
                  "sig": "https://cdn.door43.org/en/gen/v3/ulb.pdf.sig"
                },
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+book",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.tsrc",
                  "sig": "https://cdn.door43.org/en/gen/v3/ulb.tsrc.sig"
                },
                {
                  "package_version": "3",
                  "mime_type": "audio/mpeg",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.mp3",
                  "sig": "https://cdn.door43.org/en/gen/v3/ulb.mp3.sig"
                }
              ]
            },
            {
              "slug": "udb",
              "name": "Unlocked Dynamic Bible",
              "type": "book",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "udb",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "2.4",
                  "mime_type": "text/usfm",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/udb.usfm",
                  "sig": "https://cdn.door43.org/en/gen/v3/udb.usfm.sig"
                },
                {
                  "package_version": "2.1.1",
                  "mime_type": "text/osis",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.osis",
                  "sig": "https://cdn.door43.org/en/gen/v3/udb.osis.sig"
                },
                {
                  "package_version": "1.7",
                  "mime_type": "application/pdf",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/ulb.pdf",
                  "sig": "https://cdn.door43.org/en/gen/v3/udb.pdf.sig"
                },
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+book",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/udb.tsrc",
                  "sig": "https://cdn.door43.org/en/gen/v3/udb.tsrc.sig"
                },
                {
                  "package_version": "3",
                  "mime_type": "audio/mpeg",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/udb.mp3",
                  "sig": "https://cdn.door43.org/en/gen/v3/udb.mp3.sig"
                }
              ]
            },
            {
              "slug": "tn",
              "name": "translationNotes",
              "type": "help",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "tn",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+help",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/tn.tsrc",
                  "sig": "https://cdn.door43.org/en/gen/v3/tn.tsrc.sig"
                }
              ]
            },
            {
              "slug": "tq",
              "name": "translationQuestions",
              "type": "help",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "tq",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+help",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/gen/v3/tq.tsrc",
                  "sig": "https://cdn.door43.org/en/gen/v3/tq.tsrc.sig"
                }
              ]
            }
          ]
        },
        {
          "name": "translationWords",
          "desc": "",
          "slug": "bible",
          "icon": "https://cdn.door43.org/en/bible/v3/icon.jpg",
          "sort": 99,
          "categories": [],
          "resources": [
            {
              "slug": "tw",
              "name": "translationWords",
              "type": "dict",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "tw",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+dict",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/bible/v3/tw.tsrc",
                  "sig": "https://cdn.door43.org/en/gen/v3/tw.tsrc.sig"
                }
              ]
            }
          ]
        },
        {
          "name": "Translate",
          "desc": "",
          "slug": "ta-translate",
          "icon": "https://cdn.door43.org/en/ta-translate/v3/icon.jpg",
          "sort": 100,
          "categories": [
            "ta"
          ],
          "resources": [
            {
              "slug": "vol1",
              "name": "Vol 1",
              "type": "man",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "vol1",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+man",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/ta-translate/v3/vol1.tsrc",
                  "sig": "https://cdn.door43.org/en/ta-translate/v3/vol1.tsrc.sig"
                }
              ]
            },
            {
              "slug": "vol2",
              "name": "Vol 2",
              "type": "man",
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
                "checks_performed": [
                  "keyword",
                  "metaphor",
                  "etc..."
                ],
                "source_translations": [
                  {
                    "language_slug": "en",
                    "resource_slug": "vol2",
                    "version": "3"
                  }
                ],
                "version": "3"
              },
              "formats": [
                {
                  "package_version": "1.0",
                  "mime_type": "application/ts+man",
                  "modified_at": 20151222120130,
                  "url": "https://cdn.door43.org/en/ta-translate/v3/vol2.tsrc",
                  "sig": "https://cdn.door43.org/en/ta-translate/v3/vol2.tsrc.sig"
                }
              ]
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
        "someid": " Some label"
      }
    }
  ],
  "catalogs": [
    {
      "slug": "langnames",
      "modified_at": 20151222120130,
      "url": "https://cdn.door43.org/v3/langnames.json"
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

* `languages > projects > resources > type`: indicates the type of resource represented. See [Resource Containers](http://discourse.door43.org/t/resource-containers/53) for more information about resource types.

* `languages > projects > resources > formats`: provides links to the resource content in a number of different formats.
 * The `mime_type` field indicates the type of content that is available. In particular, the `application/ts` formats are resource containers which will most often be used by translation apps such as translationStudio. The `[+suffix]` indicates the type of resource container being used. See [Resource Containers](http://discourse.door43.org/t/resource-containers/53) for more information.

* `languages > projects > resources > status > translate_mode`: indicates how/if the resource is translatable. 
 * `all`: the resource is always translatable.
 * `gl`: the resource is only translatable when gateway language mode is activated within the app.
 * `none`: the resource is never translatable.

* `catalogs`: provides links to other supporting content.

* version numbers in the urls such as `v3` indicate the version of the resource or asset. This is not the same as the api version seen in the catalog url. Resources and assets may be updated freely so long as they are organized under the correct version directory. In this way older catalogs will continue to function properly off of the old resources and assets while not inhibiting new versions of the catalog.

* `languages > projects > chunks_url`: provides a catalog of versification system defined chunks used in splitting a book. See [Chunk Markers](http://discourse.door43.org/t/chunk-markers/87) for more information.

* `languages > versification_labels`: provides human readable labels to the different versification systems available in the catalog. These labels may be used, for example, when a user imports raw content such as usfm and are given the opportunity to select the appropriate versification system.

#Usages

##Translating
When used by a translation application the `application/x.res-container` format will most often be used as the source translation. Other formats may also be used.

##Consuming
When used by a consuming application (a read only application) any format may be used.