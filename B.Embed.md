# Embedding service + Web
> Back to [Home](Home)

http://embed.europeana.eu/

Provides public per-object embedding endpoints showing the image and basic metadata. These endpoints are going to be developed and prepared for integration with Europeana portal:

- oEmbed provider (at http://embed.europeana.eu/oembed/[UNIQUE-ID]) (static image)
- iFrame embedding (at http://embed.europeana.eu/[UNIQUE-ID]) (zoomable viewer or static image)
- IIIF protocol Metadata API (at http://embed.europeana.eu/iiif/[UNIQUE-ID]/manifest.json) (IIIF service)

All these services are going to use the IIIF Image API service for getting the image content in an appropriate form and size.

On the same domain runs also administration with a private:

- Ingestion API endpoint (at http://embed.europeana.eu/ingest) to add/delete objects to/from database and shared storage (Amazon S3) documented bellow.

On the same virtual machine (but optionally on a separate one in future) can run also the ingestion task itself, which is downloading the remote media file, converting it into JPEG2000 for the online distribution and uploading it to Amazon S3 together with the status record update in the database.
