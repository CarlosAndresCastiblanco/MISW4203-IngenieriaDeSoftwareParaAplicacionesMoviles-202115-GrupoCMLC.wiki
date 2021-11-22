# Entrega iteración 2

- [Acta de Reunión Semana 5](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/wiki/Acta5)
- [Acta de Reunión Semana 6](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/wiki/Acta6)

## Historias de usuario seleccionadas:

- [HU05 - Listar Coleccionistas](HU05)
- [HU06 - Consultar detalle de Coleccionista](HU06)
- [HU07 - Crear Álbum](HU07)

## Estrategia de pruebas

### <a href="https://uniandes-my.sharepoint.com/:w:/g/personal/ma_duran13_uniandes_edu_co/EfKe97tutlpBk4S5yzbHqrEBLhRk8H4tx8VelIQgeUkRow?e=PiRviL" target="_blank">Documento de Estrategia de Pruebas</a>


## Evidencia de Ejecución Pruebas E2E Automatizadas 

###  <a href="https://uniandes-my.sharepoint.com/:v:/g/personal/l_castillo1_uniandes_edu_co/EbgFSmLbWoxOjdXzv3kMKvEBkcUi_cYpDZiwH3dBljSiMQ?e=HrgP67" target="_blank">Video Ejecución Pruebas e2e</a>
## Diseño arquitectónico

#### Diagrama de arquitectura componentes aplicación vinilos

<img src="https://user-images.githubusercontent.com/78576562/142772378-a7fe1d94-e9bc-4d1a-9756-ceedee50e549.jpg"  width="500" />

#### Diagrama de arquitectura componentes jetpack/android

<img src="https://user-images.githubusercontent.com/78576562/140654825-972a09e1-cb86-400a-9e3d-f7009b51762e.png"  width="500" />

## Grafica de velocidad Iteración 1

<img src="https://user-images.githubusercontent.com/78576562/142790226-dc6ac2e1-e0d7-40a6-b189-fc149832cec7.png"  width="700" />


## Reflexión Estimación Iteración 1

Como equipo dentro del inceptión definimos como historia de usuario base la creación de un componente que tuviera desarrollo tanto a nivel visual con activities, view-models, repository y provider ara hacer llamados GET a una API Rest más test unitarios y E2E p, con un total de 5 Story Points.
Sin embargo no tuvimos en cuenta la curva de aprendizaje que nos llevo las tecnologias despues del refactor a jetpack compose, ya que tanto la implementación funcional como los test cambian a la hora de escribirlos.
Al ser la 1 iteración nos dimos cuenta que el esfuerzo se sobre-estimo y durante la ejecución de la misma fuimos adquiriendo mayor experticia ante los errores y soluciones que agregábamos.
Por lo cual en base a lo anterior hubiera sido más exacto estimar la HU base con 8 SP, pero para posteriores iteraciones en 5SP.

## Micro-Optimizaciones

Por medio de la herramienta de IntelliJ -> Analyze -> Inspect Code se detectaron y ajustaron los issues más relevante en temas de optimización.
En el branch [feature/micro-optimizations](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/commit/e5689907081716d45ce4f0507e3847158403ed52) se puede ver a detalle cada uno de estos.

## Buenas prácticas para el consumo de memoria.

Por medio de la clase [AlbumCache](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/blob/74da51c11c152e7ad665876e04b229fa57b379a7/app/src/main/java/com/uniandes/vinilos/provider/AlbumCache.kt), se controla la persistencia de objetos tipo Album para evitar hacer nuevos llamados HTTP al api.

De esta manera en el [Repositorio de Albumes](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/blob/74da51c11c152e7ad665876e04b229fa57b379a7/app/src/main/java/com/uniandes/vinilos/repository/AlbumsRepository.kt) se hace uso de esta clase para guardar la info ya obtenida, y al momento de querer volver a utilizarla, se muestra la información cacheada.

## Buenas prácticas para evitar ANR's

Desde la integración de Jetpack Compose al proyecto, se aprovecha el uso de corrutinas, el cual ha permitido evitar la generación de ANR's, para mayor información compartimos este [enlance](https://developer.android.com/jetpack/compose/kotlin#coroutines)

## Reporte de perfilamiento

## [Reporte-Profiling](https://uniandes-my.sharepoint.com/:w:/g/personal/l_castillo1_uniandes_edu_co/EXoTQHPWEjJJmB4VW2zf9hsBSu1bhbV2gT5TgY01NugySQ?e=GDgB20)

## Vinilos App Installer (APK)

### Descargar el installer VinilosAppV1.APK <img src="https://user-images.githubusercontent.com/78576562/140658642-2e8f14a8-6edb-43ae-940c-71fdcab36017.png"  width="30" height="30" /> [Aqui](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/releases/tag/1.2.0)


<img src="https://user-images.githubusercontent.com/78576562/142801065-8cd011c8-7cce-49ad-887f-22782849f866.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/142801074-b6c2f1f0-22c8-4fd5-b66c-9d6adda3b825.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/142801076-de73a81d-3b91-43c1-af46-1d0db3a57fc8.png"  width="250" />
<img src="https://user-images.githubusercontent.com/78576562/142801078-f8e83616-4098-4670-952d-c267ad8f7741.png"  width="250" />
<img src="https://user-images.githubusercontent.com/78576562/142801079-b2c0d635-fb9b-4fcd-9445-18c9e63dc824.png"  width="250" />






 