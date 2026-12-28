# Television CL — datos EPG

Guía electrónica de programación para Television CL, generada en el repositorio privado de la aplicación. Este repositorio contiene únicamente datos de distribución autorizados, no señales de TV ni código de la aplicación.

## Endpoints

- [JSON](https://kroggodev.github.io/television-cl-data/epg/epg.json)
- [XMLTV](https://kroggodev.github.io/television-cl-data/epg/epg.xml)
- [XMLTV comprimido](https://kroggodev.github.io/television-cl-data/epg/epg.xml.gz)
- [Manifiesto](https://kroggodev.github.io/television-cl-data/epg/manifest.json)

La actualización está diseñada para ejecutarse cada seis horas, mediante el generador privado. Si la generación o validación falla, se conserva la última guía publicada. El manifiesto indica fecha de generación, cobertura y hashes SHA-256 de los archivos. Los horarios se exportan en UTC; la zona de presentación es America/Santiago.

Fuente: TecnoCentro. Los datos de programación pueden ser incompletos o sufrir cambios.
