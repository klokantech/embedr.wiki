# Technical specification

The main target of this project is to develop an open-source online image service, which enables unified access to all reusable images from the Europeana portal.

The basic structure of the service shows this diagram:

![europeana-embedding-service-diagram](https://cloud.githubusercontent.com/assets/59284/6038291/fa652f0a-ac5b-11e4-8a1a-88f91ba5c2b3.jpg)

## (A) Image services

> Details in [A.Image](A.Image)

There is a need for:
- a zoomable viewer for high-resolution scans (i.e. maps, panoramas, large photos), it means tiling of the high-resolution scans
- dynamically requested size of images (esp. thumbnails) for use on mobile devices, in responsively designed applications, it means fast efficient resizing on demand and caching of resized images

For the dynamic access to the image files has been requested a service implementing the IIIF protocol Image API (http://iiif.io/).

These are the image services, which needs to be implemented efficiently and with scalability in mind. Initial implementation to be run on Amazon infrastructure, but portable to another local infrastructure or cloud hosting.

## (B) Embedding services with metadata

> Details in [B.Embed](B.Embed)

On top of the image services, there is a request for basic metadata handling services for each image which are going to be displayed with the images. Basic metadata includes (title / caption, rights status, data provider, link to the data provider, etc).

There is a need for these embedding services:
- iFrame embedding (zoomable or static image) together with basic metadata (title, crediting, ...)
- oEmbed embedding (variable size of image) together with basic metadata
- IIIF Metadata/Presentation API with link to the Image API and containing only the basic metadata (!).

## (C) Admininstration services + public web interface

> Details in [C.Ingest](C.Ingest)

For ingestion of individual media files with related metadata, for updating and removal of records, batch ingestion, user management (?), possibly access to statistics and usage reports
- (optional) search system in a complete database of basic metadata and images
- (optional) public facing website presenting basic metadata and images and zoomable viewer for embedding