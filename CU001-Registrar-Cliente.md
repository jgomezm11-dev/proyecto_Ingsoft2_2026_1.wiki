## Caso de Uso: Registrar Cliente

| Campo              | Información |
|--------------------|-------------|
| **Autor**          | Johan Gomez – 06/03/2026 |
| **Nombre**         | Registrar cliente |
| **Descripción**    | El sistema permite registrar clientes almacenando su nombre completo, teléfono, cédula y dirección para poder asociarlos posteriormente a vehículos o servicios. |
| **Datos entrada**  | Nombre completo, teléfono, cédula, dirección |
| **Datos salida**   | Confirmación de registro del cliente |
| **Actor**          | Usuario |
| **Requerimiento base** | RQ-01, RQ-02 |
| **Precondiciones** | El usuario debe estar dentro del sistema |
| **Postcondiciones**| El cliente queda registrado en la base de datos |
| **Mockup**         | N/A |## Flujo Principal

## Flujo

| Actor | Sistema |
|------|--------|
| 1. El usuario selecciona **Registrar cliente** | |
| 2. Ingresa nombre, teléfono, cédula y dirección | |
| | 3. El sistema valida que los datos estén completos |
| | 4. Guarda la información en la base de datos |
| | 5. Muestra mensaje de registro exitoso |

## Excepciones

| Paso | Solución |
|-----|----------|
| 3. Datos incompletos | Mostrar mensaje indicando que todos los campos son obligatorios |
| 4. Error en la base de datos | Mostrar mensaje de error al usuario |

