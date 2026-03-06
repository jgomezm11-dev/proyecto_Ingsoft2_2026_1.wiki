## Diagrama de Casos de Uso

```mermaid
graph TD

Usuario((Usuario))

CU1[Registrar cliente]
CU2[Registrar vehículo]
CU3[Registrar instalador]
CU4[Registrar servicio]
CU5[Registrar trabajo de wrap]
CU6[Control de ganancia]
CU7[Servicio más rentable]
CU8[Ver ingresos diarios]

Usuario --> CU1
Usuario --> CU2
Usuario --> CU3
Usuario --> CU4
Usuario --> CU5
Usuario --> CU6
Usuario --> CU7
Usuario --> CU8
```




## Modelo Entidad Relación

```mermaid
erDiagram

CLIENTE {
string cedula
string nombre
string telefono
string direccion
}

VEHICULO {
string placa
string tipo
string marca
string modelo
int cilindraje
}

CLIENTE ||--o{ VEHICULO : posee
```