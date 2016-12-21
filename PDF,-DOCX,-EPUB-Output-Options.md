Document Status: [Draft|**Proposal**|Accepted]

*Contributed by Ethan, from https://github.com/unfoldingWord-dev/door43.org/issues/210.*

To be considered:

* https://github.com/simoncozens/sile/
* https://www.npmjs.com/package/markdown-pdf

## 1. Pandoc

It seems to be possible to use pandoc in Lambda (see [here](https://claudiajs.com/tutorials/pandoc-lambda.html)). Assuming that pandoc's output are of sufficient quality, this seems to be the best option. It supports docx, pdf, and epub outputs.

From running pandoc locally, it supports non-ASCII characters for both docx and pdf outputs. I haven't

We will have to upload a binary to AWS (probably two, since we'll also need xelatex).

## 2. Calibre

The second best choice seems to be calibre. It also supports docx, pdf, and epub outputs. It would also involve uploading a binary to Lambda.

I slightly prefer pandoc to calibre, since pandoc seems to be a more general utility, and there is a documented procedure for using it in Lambda.

## Alternatives

For the sake of completeness, here are my other findings:

### PDF

There are a bunch of HTML-to-PDF conversion tools. The one Rich mentioned, [wkhtmltopdf](http://wkhtmltopdf.org/), seems quite robust.

### Docx

The best library I could find was [html-docx-js](https://github.com/evidenceprime/html-docx-js). Not sure how well it handles non-ASCII characters. Its outputs are not supported by Microsoft Word for Mac, LibreOffice, or Google Docs.

There's also [zopyx.convert](https://pypi.python.org/pypi/zopyx.convert2/2.4.5), but it has so many external dependencies that it would be a hassle getting it to work in Lambda.

### Epub

There a few options other than pandoc and calibre. There's [web2epub](https://github.com/rupeshk/web2epub), but it only supports epub outputs, and doesn't seem to be actively maintained.

## Next Steps

If we do upload binaries to Lambda, we should ensure there are compatible with Amazon's version of Linux (see [here](https://aws.amazon.com/blogs/compute/running-executables-in-aws-lambda/) for more). I would be happy to investigate this further if necessary.