# Entrega iteración 3

- [Acta de Reunión Semana 7](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/wiki/Acta7)
- [Acta de Reunión Semana 8](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/wiki/Acta8)

## Historias de usuario seleccionadas:

- [HU03 - Listar Artistas](HU03)
- [HU04 - Consultar detalle de Artista](HU04)
- [HU09 - Crear Comentario en Álbum](HU09)

## Estrategia de pruebas

### <a href="https://uniandes-my.sharepoint.com/:w:/g/personal/ma_duran13_uniandes_edu_co/EfKe97tutlpBk4S5yzbHqrEBLhRk8H4tx8VelIQgeUkRow?e=PiRviL" target="_blank">Documento de Estrategia de Pruebas</a>


## Evidencia de Ejecución Pruebas E2E Automatizadas


###  <a href="https://uniandes-my.sharepoint.com/:v:/g/personal/l_castillo1_uniandes_edu_co/EbgFSmLbWoxOjdXzv3kMKvEBkcUi_cYpDZiwH3dBljSiMQ?e=HrgP67" target="_blank">Video Ejecución Pruebas E2E MVP con 8 HU</a>

## Evidencia de Ejecución Pruebas de Accesibilidad y Usabilidad

###  <a href="https://uniandes-my.sharepoint.com/:v:/g/personal/l_castillo1_uniandes_edu_co/EYBpGQIO5hRKjWdBeXQ26ioBFIzwohfI1wfIiSmGVPQ-YA?e=tBdRlb" target="_blank">Video Ejecución Pruebas de Accesibilidad</a> 

Desde la ejecución de código estático del IDE IntelliJ y la herramienta LINT, observamos que para la sección de usabilidad nos sugiera hacer 3 sugerencias relevante al icono de la aplicación, respecto al redondeo y la densidad independiente. 

![Lint](https://user-images.githubusercontent.com/78576562/144772766-badfd80c-20a2-4e99-9863-8a6dd7536636.png)

En pruebas de accesibilidad desde la App “Test Accessibility” no se encontraron sugerencias de accesibilidad.

![AccesibilityScanner](https://user-images.githubusercontent.com/78576562/144774553-cdd60634-d400-43b5-9ce5-a5ba2d5d1ddd.png)
 

## Diseño arquitectónico

#### Diagrama de arquitectura componentes aplicación vinilos (MVP con las 8 HU)

<img src="https://user-images.githubusercontent.com/78576562/144719471-e0513f4c-8dcf-4af4-8123-3bb06cc7b6b8.jpg"  width="700" />

#### Diagrama de arquitectura componentes jetpack/android

<img src="https://user-images.githubusercontent.com/78576562/140654825-972a09e1-cb86-400a-9e3d-f7009b51762e.png"  width="500" />

## Grafica de velocidad Iteración 2

<img src="https://user-images.githubusercontent.com/78576562/143789918-a0d44e69-d5cc-4d26-998d-55f6a00d0cec.png"  width="700" />


## Reflexión Estimación Iteración 2

De acuerdo al analisis previo para la reflexión sobre la estimación de la iteración 1 donde observamos una curva de aprendizaje un poco más lenta de lo esperads, pero teniendo la claridad de que en esta misma 1er iteración tuvimos la ganancia de temas técnicos respetamos los puntos de historia base para esta iteración 2, donde vimos un muy buen desemepeño hasta mitad de sprint donde el avance se vio un poco lento pero al finalizar se completaron el total de puntos de historia, esto quiere decir que la estimación para la iteración 2 fue satisfactoria, en base a lo aprendido en la iteración 1, donde la falla prinicipal fue tomar unos puntos de historia base para el equipo donde no había experiencia en el desarrollo. en adelante el equipo puede seguir trabajando en base a esto para estimar de forma exitosa.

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


## Vinilos App Installer/Release final (APK)

### Descargar el installer VinilosAppV1.APK <img src="https://user-images.githubusercontent.com/78576562/140658642-2e8f14a8-6edb-43ae-940c-71fdcab36017.png"  width="30" height="30" /> [Aqui](https://github.com/CarlosAndresCastiblanco/MISW4203-IngenieriaDeSoftwareParaAplicacionesMoviles-202115-GrupoCMLC/releases/tag/1.3.0)


<img src="https://user-images.githubusercontent.com/78576562/142801065-8cd011c8-7cce-49ad-887f-22782849f866.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/142801074-b6c2f1f0-22c8-4fd5-b66c-9d6adda3b825.png"  width="250"  />
<img src="https://user-images.githubusercontent.com/78576562/142801076-de73a81d-3b91-43c1-af46-1d0db3a57fc8.png"  width="250" />
<img src="https://user-images.githubusercontent.com/78576562/142801078-f8e83616-4098-4670-952d-c267ad8f7741.png"  width="250" />
<img src="https://user-images.githubusercontent.com/78576562/142801079-b2c0d635-fb9b-4fcd-9445-18c9e63dc824.png"  width="250" />






 