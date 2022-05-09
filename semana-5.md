## Semana - 5 Iteracion utilizando herramienta de Cypress y Kraken

### Parte N-1 Cypres
#### Análisis pros y contras de __Cypress__
###### Pros
1. Se puede utilizar en un navegador real  
2. Permite hacer control sobre solicitudes de red
3. Distingue entre etiquetas visibles y ocultas
4. Es muy intuitivo

###### Contras
1. Las pruebas solo se pueden escribir en JavaScript 
2. Solamente se puede probar una pestaña al mismo tiempo
3. Solo se puede hacer pruebas en un superdominio como Google o Facebook en la misma prueba

#### Parte N-1 Funcionalidad Pruebas E2E con __Cypress__
| Numero   | Funcionalidad   | Descripción  | 
|----------|-----------------|--------------| 
| 1        | Filtrar posts   |              | 
| 2        | Ordenar posts   |              | 
| 3        | Crear posts     |              | 
| 4        | Editar posts    |              | 
| 5        | Eliminar vista posts |              | 

#### Parte N-1 Escenarios Pruebas E2E con __Cypress__
| Numero| Escenario                | Instrucciones                   | Código                       | Ejecutado exitosamente      | Patron         |    
|-------|--------------------------|---------------------------------|------------------------------|-----------------------------|----------------| 
| 1  | Filtrar posts por Drafts    | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |
| 2  | Filtrar posts por Scheduled | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |
| 3  | Filtrar posts por Published | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |  
| 4  | Filtrar posts por featured  | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |
| 5  | Ordenar post por oldest     | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](chttps://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |
| 6  | Ordenar post por newest     | [Instrucciones](int-part1-esc6) | [Codigo](cod-part1-esc6) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) |   PageObject    |
| 7  | Crear post con video de YouTube | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) | PageObject  |
| 8  | Editar post con video de YouTube| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) | PageObject  |
| 9  | Agregar tag a post              | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) | PageObject  | 
| 10 | Guardar vista posts             | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) | PageObject |
| 11 | Eliminar vista posts                    | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas/cypress) | [Codigo](cod-part1-esc11) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas/cypress/test.spec.js.mp4) | PageObject |
| 12 | Escenario 12                    | [Instrucciones](int-part1-esc12) | [Codigo](cod-part1-esc12) | [Comprobante](comp-part1-esc12) | PageObject |
| 13 | Escenario 13                    | [Instrucciones](int-part1-esc13) | [Codigo](cod-part1-esc13) | [Comprobante](comp-part1-esc13) | PageObject |
| 14 | Escenario 14                    | [Instrucciones](int-part1-esc14) | [Codigo](cod-part1-esc14) | [Comprobante](comp-part1-esc14) | PageObject |
| 15 | Escenario 15                    | [Instrucciones](int-part1-esc15) | [Codigo](cod-part1-esc15) | [Comprobante](comp-part1-esc15) | PageObject |
| 16 | Escenario 16                    | [Instrucciones](int-part1-esc16) | [Codigo](cod-part1-esc16) | [Comprobante](comp-part1-esc16) | PageObject |
| 17 | Escenario 17                    | [Instrucciones](int-part1-esc17) | [Codigo](cod-part1-esc17) | [Comprobante](comp-part1-esc17) | PageObject |
| 18 | Escenario 18                    | [Instrucciones](int-part1-esc18) | [Codigo](cod-part1-esc18) | [Comprobante](comp-part1-esc18) | PageObject |
| 19 | Escenario 19                    | [Instrucciones](int-part1-esc19) | [Codigo](cod-part1-esc19) | [Comprobante](comp-part1-esc19) | PageObject |
| 20 | Escenario 20                    | [Instrucciones](int-part1-esc20) | [Codigo](cod-part1-esc20) | [Comprobante](comp-part1-esc20) | PageObject |

--------------

### Parte N-2 Kraken
#### Parte N-2 Funcionalidad Pruebas E2E con **Kraken**

#### Análisis pros y contras de __Cypress__
###### Pros
1. Lenguaje natural para escribir las pruebas lo que lo hace fácil de entender  
2. Una sesión por escenario y permite inicializar varios es escenarios casi al mismo tiempo
3. La codificación es sencilla y se puede parametrizar los atributos
4. Se pueden ejecutar instancias y dejar intervalos de tiempo de espera mientras la página carga

###### Contras
1. Si hay escenarios paralelos y si uno de estos requiere enviar el mouse quieto por que si se mueve el menú desaparece se tiene que separar el escenario 
2. Aunque sea lenguaje natural de igual manera hay que crear las funciones de acceso al dom del html
3. La documentación del web driver en internet es muy poca, aparecen más resultados de selenium y en la página de cucumber aparece código en Java
4. El manejo de variables y demás para manipularlas dependiendo del escenario es mucho más complejo que en un lenguaje como Java


#### Parte N-2 Escenarios Pruebas E2E con **Kraken**
| Numero| Escenario                | Instrucciones                   | Código                       | Ejecutado exitosamente      | Patron         |    
|-------|--------------------------|---------------------------------|------------------------------|-----------------------------|----------------| 
| 1  |Listar post filtros "Drafts", "Sheduled","Published"| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_LIST.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/b22b8c4d8acc9d9f1c74) |  GivenWhenThen  |
| 2  |Listar post filtros "Featured posts"| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_LIST.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/b22b8c4d8acc9d9f1c74) |  GivenWhenThen  | 
| 3  |Listar post sorting "oldest"| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_LIST.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/b22b8c4d8acc9d9f1c74) |  GivenWhenThen  |  
| 4  |Crear post con imágenes| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/1eb0ff3df964338b96e5) |  GivenWhenThen  | 
| 5  |Crear post con video de YouTube| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_YOUTUBE_VIDEP.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/6f55e69738fdbbdc95a2) |  GivenWhenThen  |  
| 6  |Editar nombre post y agregar imagen| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_IMAGE.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/e1b5df0504b6766ed6a6) |  GivenWhenThen  |   
| 7  |Agregar tags a Post| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_ADD_TAG.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/4f3445ccca9f89793333) |  GivenWhenThen  | 
| 8  |Editar tipo de acceso de un post| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_ACCESS.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/91cd54361b5bc3ca54ad) |  GivenWhenThen  | 
| 9  |Editar post con imagen y texto| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_IMAGE_TEXT.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/57114bac66898bb55673) |  GivenWhenThen  | 
| 10 |Editar tags de un post| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_ADD_NEW_TAG.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/40789037bc67ba0d1a67) | GivenWhenThen |
| 11 |Editar post agregando un botón| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_UPDATE_ADD_BUTTON.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/dd7aaf6650e8912d9e0c) | GivenWhenThen |
| 12 |Publicar post de forma inmediata| [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_PUBLISH.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/4a476c373fe13b3e76a9) | GivenWhenThen |
| 13 | Publicar post programado                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_PUBLISH_TIME.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/57689e18836de89d39de) | GivenWhenThen |
| 14 | Guardar vista filtro featured                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_LIST_NEW_FEATURED.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/4fec6fe1c38be0efa723) | GivenWhenThen |
| 15 | Guardar vista filtro tag new                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_LIST_NEW_TAG.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/60b4876515e413ae456d) | GivenWhenThen |
| 16 | Crear draf con markdown                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_MARKDOWN.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/c68ae2776183fda2d7e5) | GivenWhenThen |
| 17 | Edicion de draft con inclusion de imagen y nombre largo                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_LONG_NAME.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/29a1d7f075e0049b9170) | GivenWhenThen |
| 18 | Editar contenido, marcar como feature, intentar publicar desde panel de edicion la fecha anterior al dia de edicion                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_FEATURE.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/19ead935c1dc3606141e) | GivenWhenThen |
| 19 | Edicion del nombre para que comenzara por numeros, adicion de un hipervinculo, adicion de imagen de portada, modificacion de la fecha de creacion, asignacion de etiuquetas y edicion de esta asignacion                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_NAME_NUMBERS.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/41d94c2ab6b21c8dd3b3) | GivenWhenThen |
| 20 | Edicion de footer para cargar en la paginal, revision de hipervinculos presentes en este, agendar despliegue de los cambios                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/features/POST_CREATE_FOOTER.feature) | [Comprobante](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/tree/master/pruebas-kraken/reports/f3c140b3f2b0fdf5dec5) | GivenWhenThen |