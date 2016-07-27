Document Status: [Draft|**Proposal**|Accepted]

# tX Development Architecture

This document explains the layout of the tX conversion platform, defines the required input/output for each module, and demonstrates how each module is accessible from api.door43.org.  The tX API uses uses JSON.

## tX Conversion Modules

The tX conversion platform is composed of many extensible conversion modules.  Each module accepts a specific type of text format as its input and the module returns a specific type of output document.  For example, there is a `md2pdf` module that converts Markdown text into a rendered PDF.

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
* Scripture/Bible - `bible`
* translationNotes - `tn`
* translationNotes - `tn`
* translationWords - `tw`
* translationQuestions - `tq`
* translationAcademy - `ta`


### Available Conversion Options

The following list of options may be requested in the `options` array.  Not all input and output formats support all of the options.

* `"language": "en"` - Defaults to `en` if not provided, MUST be a valid IETF code, may affect font used
* `"columns": [1,2,3,4]` - Not available for `obs` input
* `"page_size": ["A4", "A5", "Letter", "Statement"]` - Not available for HTML output
* `"css": "http://some.url/your_custom_css"` - Will be used for formatting your document instead of the default
* `"line_spacing": "100%"`
* `"font": ["NotoSans", "NotoSerif"]` - Others may be added by popular request


### List of Conversion Modules

Each of these have their own Github repository and become their own AWS Lambda functions with their own API endpoint.

* [tx-md2pdf](https://github.com/unfoldingWord-dev/tx-md2pdf)
* [tx-md2docx](https://github.com/unfoldingWord-dev/tx-md2docx)
* [tx-md2html](https://github.com/unfoldingWord-dev/tx-md2html)
* [tx-usfm2pdf](https://github.com/unfoldingWord-dev/tx-usfm2pdf)
* [tx-usfm2docx](https://github.com/unfoldingWord-dev/tx-usfm2docx)
* [tx-usfm2html](https://github.com/unfoldingWord-dev/tx-usfm2html)

### Deploying Conversion Modules

Each module is initially deployed to AWS Lambda via the `apex` command.  After this, Travis CI is configured to manage continuous deployment of the module (see docs at https://docs.travis-ci.com/user/deployment/lambda).

Continuous deployment of the module should be setup such that:

* the `master` branch is deployed whenever it is updated

The deployment process looks like this:

* Code in progress lives in a `develop` or feature-named branch.
* Once code has passed automated testing and peer review it is merged into `master`.
* The merge to `master`  triggers the auto-deployment


## tX Webhook Router

The tX webhook router is a convenience function for our Gog's repositories.  This function does the following:

* Accepts the default webhook notification from `git.door43.org`
* Gets the data from the repository
* Identifies the Resource Type
* Formats the request
* Interacts with the appropriate HTML conversion module
* Uploads the resulting HTML to the appropriate S3 bucket


## tX API

### Endpoints

The tX conversion platform is available via an API, the following endpoints are supported:

* https://api.door43.org/tx - A GET request here should return this list of endpoints
* https://api.door43.org/tx/webhook - Exclusively available for webhook notifications from git.door43.org.
* https://api.door43.org/tx/md2pdf - Converts Markdown to PDF
* https://api.door43.org/tx/md2docx - Converts Markdown to DOCX
* https://api.door43.org/tx/md2html - Converts Markdown to HTML
* https://api.door43.org/tx/usfm2pdf - Converts USFM to PDF
* https://api.door43.org/tx/usfm2docx - Converts USFM to DOCX
* https://api.door43.org/tx/usfm2html - Converts USFM to HTML
* https://api.door43.org/tx/jobs/[sha256hash] - Provides status information on your conversion request

### Tokens

Every request to the tX API must include your `user_token` in your JSON object.

You may generate a token by signing in to your git.door43.org account, click the down arrow in the upper right (next to your avatar), select "Your Settings".  Click on "Applications" in the left hand bar, then select "Generate New Token".  Name the token "tX" and click "Generate Token".  Your token will be displayed at the top of the page in a light blue box (it will look something like 'd075e12826a327437800b882ae8724120b060f1a') .  Record it in a safe location for your use.

### Conversion Request Format

Your request should be a multi-part POST.  The first part should contain the binary representation of the data to be converted and the second part should contain a JSON object with your requested conversion options.  An example of the JSON object may be seen below:

```
{
    "user_token": "d075e12826a327437800b882ae8724120b060f1a",
    "resource_type": "obs",
    "options": {
        "line_spacing": "120%"
    }
}
```

Note that if you specify invalid options in your request then you will receive a *400 Bad Request* response with a JSON payload similar to:

```
    "error": "OBS resource_type does not allow columns option",
    "request_details": {
        "resource_type": "obs",
        "options": {
            "columns": 2
        }
```

### Conversion Response Format

If your request is valid, you will receive a JSON response similar to this:

```
{
    "job_status": "https://api.door43.org/tx/jobs/413a167929d2752d34539ce315c614022e495f7694308b3f08f180d33f6322ea",
    "created_at": "2016-12-27T16:32:00Z",
    "eta": 45
}
```

The `eta` field records the amount of seconds that the server expects to take to fulfill the request.  

### Conversion Job Status

You may make a GET request to the `job_status` URL at any time to check on the status of the request.  For example:

```
{
    "user_token": "d075e12826a327437800b882ae8724120b060f1a"
}
```

The response from the `job_status` URL will look like this:

```
{
    "job_data": "https://cdn.door43.org/tx/jobs/413a167929d2752d34539ce315c614022e495f7694308b3f08f180d33f6322ea",
    "data_expiration": "2016-12-28T16:32:00Z",
    "request_details": {
        "resource_type": "obs",
        "options": {
            "line_spacing": "120%"
        }
}
```

Note that `job_data` will be `null` until the job is completed.  The data will be deleted from the server 24 hours after the initial request.