## Semana - 7 Iteracion utilizando herramienta de Cypress y Kraken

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
| 5        | Eliminar vista pagina|              | 
| 6        | Filtrar paginas|              | 
| 7        | Ordenar paginas|              | 
| 8        | Crear pagina|              | 
| 9        | Editar pagina|              | 
| 10        | Eliminar vista pagina|              | 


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

