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

| Funcionalidad           | Descripción                    | 
|-------------------------|--------------------------------| 
| funcionalidad 1  |              | 
| funcionalidad 2  |              | 
| funcionalidad 3  |              | 
| funcionalidad 4  |              | 
| funcionalidad 5  |              | 

#### Parte N-2 Escenarios Pruebas E2E con **Kraken**
| Numero| Escenario                | Instrucciones                   | Código                       | Ejecutado exitosamente      | Patron         |    
|-------|--------------------------|---------------------------------|------------------------------|-----------------------------|----------------| 
| 1  | Escenario 1                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc1) | [Comprobante](comp-part2-esc1) |  GivenWhenThen  |
| 2  | Escenario 2                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc2) | [Comprobante](comp-part2-esc2) |  GivenWhenThen  | 
| 3  | Escenario 3                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc3) | [Comprobante](comp-part2-esc3) |  GivenWhenThen  |  
| 4  | Escenario 4                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc4) | [Comprobante](comp-part2-esc4) |  GivenWhenThen  | 
| 5  | Escenario 5                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc5) | [Comprobante](comp-part2-esc5) |  GivenWhenThen  |  
| 6  | Escenario 6                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc6) | [Comprobante](comp-part2-esc6) |  GivenWhenThen  |   
| 7  | Escenario 7                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc7) | [Comprobante](comp-part2-esc7) |  GivenWhenThen  | 
| 8  | Escenario 8                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc8) | [Comprobante](comp-part2-esc8) |  GivenWhenThen  | 
| 9  | Escenario 9                 | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc9) | [Comprobante](comp-part2-esc9) |  GivenWhenThen  | 
| 10 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc10) | [Comprobante](comp-part2-esc10) | GivenWhenThen |
| 11 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc11) | [Comprobante](comp-part2-esc11) | GivenWhenThen |
| 12 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc12) | [Comprobante](comp-part2-esc12) | GivenWhenThen |
| 13 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc13) | [Comprobante](comp-part2-esc13) | GivenWhenThen |
| 14 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc14) | [Comprobante](comp-part2-esc14) | GivenWhenThen |
| 15 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc15) | [Comprobante](comp-part2-esc15) | GivenWhenThen |
| 16 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc16) | [Comprobante](comp-part2-esc16) | GivenWhenThen |
| 17 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc17) | [Comprobante](comp-part2-esc17) | GivenWhenThen |
| 18 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc18) | [Comprobante](comp-part2-esc18) | GivenWhenThen |
| 19 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc19) | [Comprobante](comp-part2-esc19) | GivenWhenThen |
| 20 | Escenario 10                | [Instrucciones](https://github.com/j-albarracin-uniandes/pruebas-automatizadas/blob/master/pruebas-kraken/README.td) | [Codigo](cod-part2-esc20) | [Comprobante](comp-part2-esc20) | GivenWhenThen |