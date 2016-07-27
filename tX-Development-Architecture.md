# tX Development Architecture

This document explains the layout of the tX conversion platform, defines the required input/output for each module, and demonstrates how each module is accessible from api.door43.org.

The tX API uses uses the [JSON API](http://jsonapi.org/format/) specification.

## tX Conversion Modules

The tX conversion platform is composed of many extensible conversion modules.  Each module accepts a specific type of text format as its input and the module returns a specific type of output document.  For example, there is a `md2pdf` module that converts MarkDown text into a rendered PDF.

The conversion modules themselves are designed to be simple and extensible.  All requests to modules must be valid JSON and valid JSON will be returned.

All code for tX is run by [AWS Lambda](https://aws.amazon.com/lambda/).  Developers use [Apex](http://apex.run/), [Travis CI](https://travis-ci.org/), and [Coveralls](https://coveralls.io/).

Modules may be written in any language supported by AWS Lambda (including some that are available via "shimming").  As of July, 2016, this list includes:

* Java (v8)
* Python (v2.7)
* Node.js (v0.10 or v4.3)
* Go lang (any version)

### Text Format Types

There are two accepted input text format options:

* Markdown -`md`
* Unified Standard Format Markers - `usfm`

### Output Format Types

For each type of input, the following output formats are supported:

* PDF - `pdf`
* DOCX - `docx`
* HTML - `html`

### Resource Types

Each of these resource types affects the expected input and the rendered output of the text.  The recognized resource types are:

* Open Bible Stories - `obs`
* Scripture/Bible - `usfm`
* translationNotes - `tn`
* translationNotes - `tn`
* translationWords - `tw`
* translationQuestions - `tq`
* translationAcademy - `ta`


### Request Format


### Response Format


### Available Conversion Options

The following list of options may be requested in the `options` array.  Not all input and output formats support all of the options.

* `'columns': [1,2,3,4]` - Not available for `obs` input
* `'page_size': ['A4', 'Letter', 'half sizes...']` - Not available for HTML output
* `'css': 'http://some.url/your_custom_css'` - Will be used for formatting your document instead of the default
* `line_spacing`: '100%'`


### List of Conversion Modules

Each of these have their own Github repository and become their own AWS Lambda functions with their own API endpoint.

* tx-md2pdf
* tx-md2docx
* tx-md2html
* tx-usfm2pdf
* tx-usfm2docx
* tx-usfm2html


## tX Webhook Router

## tX API Layout
