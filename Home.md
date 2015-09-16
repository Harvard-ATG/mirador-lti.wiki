## Overview

This tool does two things:

1. Uses the [mirador](https://github.com/IIIF/mirador) image viewer to display collections of images provided by a IIIF-compliant image server.
2. Provides a way for instructors to export/import images from an iSites Slide Tool into this tool so that they can view them in Canvas.

This tool **does not** provide a way for instructors to manage their images (i.e. upload, edit, copy/move/rename, etc). It is intended to fulfill a gap while we migrate from iSites to Canvas.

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

Let's say that an instructor has an iSite with images in one or more slide tools. The process to get that into this tool is the following:

1. Request that TLT exports the slide tool(s). This data gets uploaded to a TLT S3 bucket.
2. Run the CLI tool to load the isite image metadata into the database.
3. Copy the images from the TLT S3 bucket to the IIIF image server.
4. Run the CLI tool to assign the isite images to the desired Canvas course(s). Note: this is done at the resource_link level via the LTIResource.

### Django Management Commands

To load isites images metadata and assign them to resources, use the following django management commands:

```sh
$ ./manage.py load_isite_images [s3_bucket] --aws-key=[aws_key] --aws-secret=[aws_secret]
$ ./manage.py assign_isite_images [resource_id] [keyword] --topic_id [topic_id]
```