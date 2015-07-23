# Image service
> Back to [Home](Home)

http://iiif.embedr.eu/

The purpose of image service is to serve via IIIF protocol the high-resolution images available in the shared storage (S3). It will serve from an URL similar to:
```
http://iiif.embedr.eu/[UNIQUE-ID]/[SEQUENCE_ORDER]
```
The UNIQUE-ID (supplied during ingestion process) must exist at the time of the request to image service as a key in the shared storage (Amazon S3).

The SEQUENCE_ORDER is optional parameter and it is used in case if one item has more than one image.

The image service can be hidden behind the elastic load balancer (ELB), which can automatically split traffic to multiple virtual machines (EC2), if there is a high demand on the service. It is in detail described bellow.

The image service delivers an alternative service to the existing http://europeanastatic.eu/. Instead of a small image such as:


[http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbvpb.mcu.es%2Fi18n%2Fcatalogo_imagenes%2Fimagen_id.cmd%3FidImagen%3D1239853](http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbvpb.mcu.es%2Fi18n%2Fcatalogo_imagenes%2Fimagen_id.cmd%3FidImagen%3D1239853)

![](http://europeanastatic.eu/api/image?uri=http%3A%2F%2Fbvpb.mcu.es%2Fi18n%2Fcatalogo_imagenes%2Fimagen_id.cmd%3FidImagen%3D1239853)

it is possible to preview the image in full resolution, such as the one available from:

[http://bvpb.mcu.es/i18n/catalogo_imagenes/imagen_id.cmd?idImagen=1239853]
(http://bvpb.mcu.es/i18n/catalogo_imagenes/imagen_id.cmd?idImagen=1239853)

The IIIF endpoint is able to provide the image in any desired size (width / height in pixels) or even in a form of tiles for zoomable viewer. Any specified regions from the original high-resolution image can be extracted on demand, as demonstrated at the IIIF page:

[http://iiif.io/#try-it](http://iiif.io/#try-it)

The IIIF endpoint will use an UNIQUE-ID specified during ingestion and offer level2 of compliance for the protocol standard with parameters similar to (for first image in sequence or if the item doesn't have sequence):

```
http://iiif.europeana.eu/iiif/[UNIQUE-ID]/info.json
http://iiif.europeana.eu/iiif/UNIQUE-ID/0,1200,5213,2242/500,/0/native.jpg
... etc ...
```

If the item has sequence, the IIIF endpoint can be used like (for second and another images in sequence):

```
http://iiif.europeana.eu/iiif/[UNIQUE-ID]/[SEQUENCE_ORDER]/info.json
http://iiif.europeana.eu/iiif/UNIQUE-ID/[SEQUENCE_ORDER]/0,1200,5213,2242/500,/0/native.jpg
... etc ...
```
Preview of such service is available live on the URL: http://klokantech.github.io/iiifviewer/ and http://iiif.klokantech.com/.