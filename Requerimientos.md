# 📊 ANÁLISIS

## Requisitos Funcionales

### 1. Gestión de Vehículos

El sistema debe permitir:

* Registrar tipo (Moto / Carro)
* Placa
* Marca
* Modelo
* Cilindraje (si aplica)
* Asociar el vehículo a un cliente
* Guardar historial completo de servicios realizados

---

### 2. Gestión de Clientes

Debe permitir registrar y almacenar:

* Nombre completo
* Teléfono
* Cédula
* Dirección

Un cliente puede tener múltiples vehículos.

---

### 3. Gestión de Servicios

Servicios principales:

* Diseño para motos
* PPF brillante
* PPF mate
* Grab Wrap parcial
* Kits PPF

El sistema debe:

* Registrar tipo de servicio
* Registrar precio
* Registrar costo de material
* Calcular utilidad bruta automáticamente
* Calcular utilidad neta automáticamente
* Calcular comisión del instalador (25% variable según servicio)

---

### 4. Gestión Financiera

El sistema debe:

* Registrar ingresos por servicio
* Diferenciar ingresos por tipo de servicio
* Registrar gastos generales:

  * Arriendo
  * Herramientas
  * Materiales
  * Servicios públicos
* Calcular utilidad bruta
* Calcular utilidad neta
* Generar reporte diario
* Generar reporte mensual
* Calcular automáticamente el pago semanal del instalador
* Permitir registrar adelantos de salario
* Mostrar cuánto se debe pagar a cada empleado

---

### 5. Sistema de Citas

Debe incluir:

* Calendario visual por días
* Capacidad de 5 a 7 motos por día
* Visualización de citas programadas
* Marcar como:

  * Agendada
  * Finalizada
  * No asistió
  * Reagendada
* Registro del motivo si no asistió

---

### 6. Inventario

Materiales controlados:

* Vinilo reflectivo
* Vinilo normal
* PPF brillante
* PPF mate
* Herramientas

Debe permitir:

* Registrar metros iniciales manualmente
* Registrar compra de nuevo material
* Descontar centímetros utilizados manualmente por servicio
* Generar alerta de inventario bajo
* Historial de movimientos de inventario

---

### 7. Roles

Se definen dos roles:

* Administrador (control total)
* Instalador (solo registro operativo, no acceso financiero)

---

### 8. Historial del Sistema

El sistema debe registrar:

* Fecha de modificación
* Última actualización realizada
* Registro de cambios en datos importantes

---

## Requisitos No Funcionales

* Desarrollo en Laravel.
* Funcionamiento en red local.
* Respaldo automático en la nube.
* Interfaz moderna con colores corporativos negro y verde.
* Dashboard analítico con gráficos.
* Sistema estable y de carga rápida.

---