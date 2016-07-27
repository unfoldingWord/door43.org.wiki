Document Status: [**Draft**|Proposal|Accepted]

# tX Development Architecture

This document explains the layout of the tX conversion platform, defines the required input/output for each module, and demonstrates how each module is accessible from api.door43.org.  The tX API uses uses JSON.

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

Your request should be a multi-part POST.  The first part should contain the binary representation of the data to be converted and the second part should contain a JSON object with your requested conversion options.  An example of the JSON object may be seen below:

```
{
    "resource_type": "obs",
    "options": {
        "line_spacing": "120%"
    }
}
```

### Response Format

If your request is valid, you will receive a JSON response similar to this:

```
{
    "job_status": "https://api.door43.org/tx/jobs/413a167929d2752d34539ce315c614022e495f7694308b3f08f180d33f6322ea",
    "created_at": "2016-12-27T16:32:00Z",
    "eta": 45
}
```

The `eta` field records the amount of seconds that the server expects to take to fulfill the request.  You may make a GET request to the `job_status` URL at any time to check on the status of the request.

The response from the `job_status` URL will look like this:

```
{
    "job_data": "https://api.door43.org/tx/jobs/413a167929d2752d34539ce315c614022e495f7694308b3f08f180d33f6322ea",
    "data_expiration": "2016-12-28T16:32:00Z",
    "request_details": {
        "resource_type": "obs",
        "options": {
            "line_spacing": "120%"
        }
}
```

Note that `job_data` will be `null` until the job is completed.  The data will be deleted from the server 24 hours after the initial request.


### Available Conversion Options

The following list of options may be requested in the `options` array.  Not all input and output formats support all of the options.

* `"columns": [1,2,3,4]` - Not available for `obs` input
* `"page_size": ["A4", "Letter", "half sizes..."]` - Not available for HTML output
* `"css": "http://some.url/your_custom_css"` - Will be used for formatting your document instead of the default
* `"line_spacing": "100%"`

Note that if you specify invalid options in your request then you will receive a *400 Bad Request* response with a JSON payload similar to:

```
    "error": "OBS resource_type does not allow columns option",
    "request_details": {
        "resource_type": "obs",
        "options": {
            "columns": 2
        }
```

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
