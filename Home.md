## Overview

This tool does two things:

1. Uses the [mirador](https://github.com/IIIF/mirador) image viewer to display collections of images provided by a IIIF-compliant image server.
2. Provides a way for instructors to export/import images from an iSites Slide Tool into this tool so that they can use them in Canvas.

See the sections below for a description of the tool components and processes.

## Tool Components

The Mirador LTI tool is composed of two "apps":

1. **iiif**: this app is responsible for generating the IIIF-presentation data (manifests) in JSON format.
2. **mirador**: this app is responsible for displaying a page that contains the mirador image viewer.

### IIF app

TODO

### Mirador app

TODO

## Tool Processes

TODO

### Django Management Commands

To load isites images metadata and assign them to resources, use the following django management commands:

```sh
$ ./manage.py load_isite_images [s3_bucket] --aws-key=[aws_key] --aws-secret=[aws_secret]
$ ./manage.py assign_isite_images [resource_id] [keyword] --topic_id [topic_id]
```