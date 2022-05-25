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
| 1. Registrar los datos de entrada |    |
| 2. Hacer click sobre el boton "Buscar"  | 3.Validar que los datos no esten vacios |
|  | 4.Validar que los datos de entrada coincidan con un estudiante ya registrado. |
|  | 5.Imprimir los datos del estudiante y la nota final. |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 1.Los datos no son vacioss | 1.1.No almaceno. |
| | 1.2.Mensaje en pantalla "Datos vacios".  |
| | 1.3.Volver a pantalla de buscar estudiante. |
| 2.Los datos no coinciden con un estudiante registrado |2.1.Mensaje en pantalla "Estudiante no registrado". |
| | 2.2.Volver a pantalla de buscar estudiante. |