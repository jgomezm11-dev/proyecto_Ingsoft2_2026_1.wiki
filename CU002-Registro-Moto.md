## Caso de Uso: Registro Moto

| Campo              | Información                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Autor              | Johan Gomez – 06/03/2026                                                                                                                 |
| Nombre             | Registrar vehículo                                                                                                                       |
| Descripción        | El sistema permite registrar vehículos asociados a un cliente almacenando tipo de vehículo, placa, marca, modelo y cilindraje si aplica. |
| Datos entrada      | Tipo vehículo, propietario, placa, marca, modelo, cilindraje                                                                             |
| Datos salida       | Confirmación de registro del vehículo                                                                                                    |
| Actor              | Usuario                                                                                                                                  |
| Requerimiento base | RQ-03, RQ-04                                                                                                                             |
| Precondiciones     | Debe existir un cliente registrado                                                                                                       |
| Postcondiciones    | El vehículo queda registrado y asociado al cliente                                                                                       |
| Mockup             | N/A                                                                                                                                      |


## Flujo

| Actor                                           | Sistema                                   |
| ----------------------------------------------- | ----------------------------------------- |
| 1. El usuario selecciona **Registrar vehículo** |                                           |
| 2. Selecciona el cliente propietario            |                                           |
| 3. Ingresa los datos del vehículo               |                                           |
|                                                 | 4. El sistema valida los datos            |
|                                                 | 5. Guarda el vehículo en la base de datos |
|                                                 | 6. Muestra mensaje de registro exitoso    |

## Excepciones

| Paso                  | Solución                                                     |
| --------------------- | ------------------------------------------------------------ |
| 3. La placa ya existe | Mostrar mensaje indicando que el vehículo ya está registrado |
