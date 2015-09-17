## Overview

This tool provides a way for instructors to take images from an iSites Slide Tool and view them in their Canvas course. It uses the [mirador](https://github.com/IIIF/mirador) image viewer to display collections of images, which are available through a [IIIF-compliant image server](http://iiif.io/api/image/2.0/). We are currently using the [loris](https://github.com/loris-imageserver/loris) implementation of the IIIF image specification.

This tool **does not** provide a way for instructors to manage their images (i.e. upload, edit, copy/move/rename, etc). It is intended to fulfill a gap while we migrate from iSites to Canvas.

The documentation below is intended for developers so they can understand the architecture and components of the project.

## Architecture

The four main parts of this project are:

1. Django Project Server (LTI launcher, mirador viewer, and metadata service)
2. Postgres Database (metadata store)
3. IIIF Image Server (image manipulation)
4. AWS S3 Bucket (image store)

Typical communication patterns are as follows:
```
Manual process to load metadata:
Django  ---> AWS S3 Bucket

LTI Launch:
Browser ---> Django ---> Postgres
Browser ---> IIIF Image Server ---> AWS S3 Bucket
```

The Django project contains the functionality for rendering the mirador image viewer and serving metadata in IIIF format. The postgres database is primarily used to store metadata as well as other data specific to the django applications. Note that the django applications themselves are discussed in more detail in the next section.

The IIIF image server provides a standardized way to access and manipulate images (IIIF). This is required by the [mirador](https://github.com/IIIF/mirador) image viewer, which provides panning and zooming functionality which takes advantage of the image server's capabilities.

The AWS S3 service is where the original images are stored. Generally speaking, these are large, high-resolution images. The Django project only accesses S3 to discover what images are available and load metadata about those images. It does not link directly to the images themselves on S3. Instead, it links to images through the IIIF image server. The [loris](https://github.com/loris-imageserver/loris) image server is [configured](https://github.com/loris-imageserver/loris/blob/development/doc/resolver.md) to use the ```SimpleHTTPResolver``` which fetches and caches images stored on the S3 bucket.

## Django Project Apps

The Mirador LTI tool is composed of two "apps":

1. **iiif**: this app is responsible for generating the [IIIF-presentation data](http://iiif.io/api/presentation/2.0/) (manifests) in JSON format.
2. **mirador**: this app is responsible for displaying a page that contains the mirador image viewer.

In an LTI context such as a course in Canvas, an instance of this tool is uniquely identified by its *resource_link_id*. Each placement in the course, whether it's in the course navigation, a module, or wherever, will have a different *resource_link_id*. In the tool, this is represented by the **LTIResource** model, which captures the *resource_link_id* as well as some other context values. For the purposes of the tool, whenever you would use *resource_link_id*, use *LTIResource.id* instead. Note that the **LTIResource** model comes from [django-app-lti](https://github.com/Harvard-ATG/django-app-lti).

### Schema

See *mirador/models.py*:

- **LTIResource**: represents an instance of the tool
- **ImageCollection**: a collection of images
- **ImageSource**: an image and its metadata
- **LTIResourceImages**: many-to-many mapping of images to resources, and optionally grouped in collections:  ```(resource, image, collection)```
- **IsiteImage**: represents the collection of isite images that are available for assignment. Assignment involves creating an **ImageSource** and associating it with an **LTIResource** through **LTIResourceImages**.

 
### IIIF app

The IIIF app is the metadata producer for the project. It creates **manifest** documents that contain references to images hosted on a IIIF-compliant image server, and metadata about those images (i.e. label, format, description, width/height, etc). 

Manifests are identified by *resource_id* and optionally, *collection_id*. To request a manifest of images for the resource (i.e. all images across collections):

- /iiif/<resource_id>/manifest.json

Or to request a subset of images belonging to a specific collection:

- /iiif/<resource_id>:<collection_id>/manifest.json

A complete request/response looks something like this:

*Request:*
```plaintext
GET http://mirador-server/iiif/1/manifest.json HTTP/1.1
```

*Response:*
```json
{
    "@context": "http://iiif.io/api/presentation/2/context.json",
    "@id": "http://mirador-server/iiif/1/manifest.json",
    "@type": "sc:Manifest",
    "description": "Manifest of resource images",
    "label": "Manifest",
    "sequences": [
        {
            "@id": "http://mirador-server/iiif/1/sequence/1.json",
            "@type": "sc:Sequence",
            "canvases": [
                {
                    "@id": "http://mirador-server/iiif/1/canvas/29.json",
                    "@type": "sc:Canvas",
                    "height": 100,
                    "images": [
                        {
                            "@type": "oa:Annotation",
                            "on": "http://mirador-server/iiif/1/canvas/29.json",
                            "resource": {
                                "@id": "http://mirador-server/iiif/1/resource/29.json",
                                "@type": "dctypes:Image",
                                "service": {
                                    "@id": "http://iiif-image-server/loris/k104232/1415411/manage1b_1244190334671_204.jpg",
                                    "profile": "http://iiif.io/api/image/2/level1.json"
                                }
                            }
                        }
                    ],
                    "label": "10mundoindi.jpg",
                    "width": 100
                },
                {
                    "@id": "http://mirador-server/iiif/1/canvas/30.json",
                    "@type": "sc:Canvas",
                    "height": 100,
                    "images": [
                        {
                            "@type": "oa:Annotation",
                            "on": "http://mirador-server/iiif/1/canvas/30.json",
                            "resource": {
                                "@id": "http://mirador-server/iiif/1/resource/30.json",
                                "@type": "dctypes:Image",
                                "service": {
                                    "@id": "http://iiif-image-server/loris/k104232/1415411/manage3b_1215246251536_426.jpg",
                                    "profile": "http://iiif.io/api/image/2/level1.json"
                                }
                            }
                        }
                    ],
                    "label": "LaConquista.jpg",
                    "width": 100
                }
            ],
            "label": "Default order"
        }
    ]
}
```
### Mirador app

The Mirador app handles the LTI launch and then renders the mirador image viewer library, which consumes the metadata generated by the IIIF app. The metadata is passed to the mirador image viewer in the form of URLs to manifest documents. So the only thing that the Mirador app really needs to know is *what* URLs to pass to the image viewer library. This is based on the **LTIResourceImages** model that associates images to resources and collections. 

## Tool Processes

Let's say that an instructor has an iSite with images in one or more slide tools. The process to get that into this tool is the following:

1. Request that TLT exports the slide tool(s). This data gets uploaded to a TLT S3 bucket.
2. Run the CLI tool to load the isite image metadata into the database.
3. Copy the images from the TLT S3 bucket to the ATG S3 bucket.
4. Run the CLI tool to assign the isite images to the desired Canvas course(s). Note: this is done at the resource_link level via the LTIResource.

### Django Management Commands

To load isites images metadata and assign them to resources, use the following django management commands:

```sh
$ ./manage.py load_isite_images [s3_bucket] --aws-key=[aws_key] --aws-secret=[aws_secret]
$ ./manage.py assign_isite_images [resource_id] [keyword] --topic_id [topic_id]
```