# LaserDiego

Proyecto de una cortadora láser de tres ejes con movimiento CoreXY, diseñada en FreeCAD. La electrónica indicada para el proyecto es una BIGTREETECH Manta M4P con Klipper; se utiliza LightBurn para preparar y enviar trabajos.

## Diseño mecánico

El modelo principal del equipo y sus piezas de ensamblaje se encuentra en:

- [Ensamblaje LaserDiego para publicar (FreeCAD)](DijujosFreeCad/EnsamblajeLAserDiegoPublicar.FCStd)
- [Piezas y modelos disponibles](DijujosFreeCad/)

Abre el archivo `.FCStd` con FreeCAD para explorar el conjunto. En la misma carpeta hay modelos STL y 3MF de algunos soportes y otras piezas. Comprueba las dimensiones y la orientación de cada pieza antes de fabricarla.

## Electrónica y control

- Placa: BIGTREETECH Manta M4P.
- Control: Klipper.
- Preparación de trabajos: LightBurn.
- La integración con LightBurn y la configuración específica de la máquina están pendientes de documentar y verificar.

La configuración específica de Klipper para esta máquina todavía no está incluida. La documentación y los ejemplos de terceros se pueden consultar en las fuentes de sus respectivos fabricantes.

## Estado de la documentación

Faltan por incorporar o verificar la lista de materiales, las dimensiones y el área de trabajo, las instrucciones de montaje y cableado, la configuración concreta de Klipper, el procedimiento de conexión con LightBurn. El material de terceros conserva sus propias condiciones de uso; revisa su procedencia y licencia antes de redistribuirlo.

Antes de poner en marcha una cortadora láser, adapta la protección ocular y el cerramiento al láser instalado, utiliza extracción adecuada y verifica los sistemas de parada y seguridad de la máquina.

## Licencia

El diseño y la documentación originales de LaserDiego se ofrecen bajo [Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional](LICENSE). Se permite compartir y adaptar el material con atribución, para fines no comerciales y compartiendo las adaptaciones bajo la misma licencia. Para usos comerciales, contacta con el titular de los derechos. Los componentes de terceros conservan sus propias licencias y derechos.
