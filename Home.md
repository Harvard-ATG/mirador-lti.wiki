## Overview

This tool does two things:

1. Uses the [mirador](https://github.com/IIIF/mirador) image viewer to display collections of images provided by a [IIIF-compliant image server](http://iiif.io/api/image/2.0/).
2. Provides a way for instructors to export/import images from an iSites Slide Tool into this tool so that they can view them in Canvas.

This tool **does not** provide a way for instructors to manage their images (i.e. upload, edit, copy/move/rename, etc). It is intended to fulfill a gap while we migrate from iSites to Canvas.

## Project Apps

The Mirador LTI tool is composed of two "apps":

1. **iiif**: this app is responsible for generating the [IIIF-presentation data](http://iiif.io/api/presentation/2.0/) (manifests) in JSON format.
2. **mirador**: this app is responsible for displaying a page that contains the mirador image viewer.

In an LTI context such as a course in Canvas, an instance of this tool is uniquely identified by its *resource_link_id*. Each placement in the course, whether it's in the course navigation, a module, or wherever, will have a different *resource_link_id*. In the tool, this is represented by the **LTIResource** model, which captures the *resource_link_id* as well as some other context values. For the purposes of the tool, you whenever you would use *resource_link_id*, you should use *LTIResource.id* instead. Note that the **LTIResource** model comes from [django-app-lti](https://github.com/Harvard-ATG/django-app-lti).

### Schema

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

The Mirador app is a consumer of the metadata generated by the IIIF app. The Mirador app is primarily responsible for handling an LTI launch and then rendering a page that loads the Mirador image viewer library. The image viewer takes URLs to manifests, which in our case, will be URLs to the IIIF app. The sequence of events will look like this:

```plaintext
Client ----------------> Server: Mirador App
<------ returns page with mirador JS library and links to manifests from the IIIF app

Client ----------------> Server: IIIF App
<------ returns manifest.json for a given resource/collection
```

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