# Ingestion API for individual images or batches
> Back to [Home](Home)

There are two Ingestion API HTTP endpoints. They are used exclusively by a selected group of privileged users - i.e. the trusted administrators, not third parties nor general public.

To use this API, the client first does an authenticated HTTP POST request to the ingestion end point with a JSON document containing a list of records to be updated in the image embedding system. Every record must specify an "id" field that uniquely identifies it across different requests, and consequently serves as the IIIF Image service identifier. Using this identifier, the client can update a record that is already in the system, or even delete it. It is up to the client to map these identifiers to source images and their metadata. The identifier must be a string conforming to regular expression `[-_.:~a-zA-Z0-9]{1,256}`.

Records to be added or updated must also specify source image URL in the "url" field, and may optionally specify additional metadata fields. Records to be deleted must be marked with an explicit "status" field set to "deleted" and must not specify any other fields.

The following is an example of a JSON document that either creates or updates the ID-1 record, and deletes the ID-2 record.

```json
[
  {
    "id": "ID-1",
    "url": "http://provider.eu/link/to/highres/image.jpg",
    "rights": "CC-BY",
    "provider": "Name of institution",
    "provider_link": "http://provider.eu/link-to-image"
  },
  {
    "id": "ID-2",
    "status": "deleted"
  }
]
```

Processing of each ingestion request either succeeds or fails in its entirety. If any record in the JSON request is invalid, or the processing fails for any reason, the whole request is abandoned, and an appropriate HTTP status code is returned.

After a successful processing of an ingestion request:

- Records marked to be deleted will be removed from the embedding system. As long as the deleted record is properly formed, this action will never fail, even if there is no record with the given identifier.
- Existing records will have their metadata information updated and new records will have their metadata information added.
- New records, and existing records that changed their "url", field will be added to a background queue that downloads source images and transcodes them to JPEG2000 format appropriate for serving via the IIIF Image service.
- The service responds with status code 200 and a JSON object with a single field "batch_id" specifying a unique batch identifier of this request.

Using the batch identifier returned from an ingestion request, the client can then issue HTTP GET requests to the status end point. The service will respond with a JSON document specifying the state of background processing of all the records that were part of the original ingestion request. See below for an example response corresponding to the ingestion batch above.

```json
[
  {
    "id": "ID-1",
    "status": "ok"
  },
  {
    "id": "ID-2",
    "status": "deleted"
  }
]
```

The "status" field has several possible values:
- "ok": The image is ready to be served.
- "pending": The image is waiting in the queue to be downloaded and transcoded.
- "error": The image can not be downloaded or transcoded. The "message" field will specify details.
- "deleted": The record has been deleted.

Shared access to read-only disk storage with the cache of transcoded media files prepared for image server distribution (JP2 or pyramid TIFF) can be implemented via a shared network file system (NAS) or on Amazon via S3FS-FUSE or alternatively via custom transfer scripts. Most of the files in the cache are expected to have size of a few megabytes (thanks to JPEG2000 compression) so there should not be substantial delay caused by transfers between S3 and EC2. Storage would need to distribute the identifiers to multiple directories for efficient access to individual files. Prefixes from the identifier are going to be turned into a directory structure ensuring lower number of files per single directory.

Amazon may have lower disk I/O performance then traditional hardware appliances. Tests regarding disk I/O performance on the AWS platform may be required to ensure expected high-speed delivery.