### Buscar-estudiante
## Identificación

| Campo| Información|
| -----| ---- |
| Nombre |  Buscar estudiante. |
| Descripción |Al ingresar el codigo de un estudiante ya registrado, aparecerá los datos del estudiante,  Código del estudiante  , nombre del estudiante ,la materia, las 4 notas y la nota final. |
| Datos entrada| Codigo del estudiante y materia.  |
| Datos salida| Nombre del estudiante,Codigo del estudiante y la nota final. |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![Listado caso 3](https://user-images.githubusercontent.com/99378761/170173086-2790c861-80b1-4b85-910b-54727728d275.png) 
| Autor | Cobos - 22/05/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Ingresar el codigo |  2. Validar que el codigo ya halla sido registrado.  |
| 2. Escoger la materia.  | 4.Validar que la materia coincida con el codigo del estudiante ya registrado. |
| 5. Imprimir los datos del estudiante registrado.  |  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1.Ingresa un codigo de un estudiante no registrado | 1.1.Llevar a pantalla de generar nota final  |
| 1.Ingresa un codigo de un estudiante no registrado | 1.1.Llevar a pantalla de generar nota final  |