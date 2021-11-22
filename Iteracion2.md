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

## Buenas prácticas para evitar ANR's

Desde la integración de Jetpack Compose al proyecto, se aprovecha el uso de corrutinas, el cual ha permitido evitar la generación de ANR's, para mayor información compartimos este [enlance](https://developer.android.com/jetpack/compose/kotlin#coroutines)

## Reporte de perfilamiento

[Reporte-Profiling]()

## Vinilos App Installer (APK)

### Descargar el installer VinilosAppV1.APK <img src="https://user-images.githubusercontent.com/78576562/140658642-2e8f14a8-6edb-43ae-940c-71fdcab36017.png"  width="30" height="30" /> [Aqui](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/releases/tag/1.2.0)



<img src="https://user-images.githubusercontent.com/78576562/142799556-0f210c1e-d23c-4a45-a918-9415cea048d6.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/142799558-e6a27045-7e09-4a1a-a018-fdbd020ff54d.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/140656427-659ef27c-9f26-4dc4-abb4-2aec1649c3e1.png"  width="250" />
<img src="https://user-images.githubusercontent.com/78576562/142799560-91c46a24-9a29-4d87-a3df-9956c44b4f7c.png"  width="250" />




 