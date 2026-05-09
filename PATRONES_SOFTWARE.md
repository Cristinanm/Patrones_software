# Patrones de Diseño Aplicados al Sistema de Multas

#  1. Factory Method

Factory Method permite crear objetos sin depender directamente de una clase específica. En lugar de crear los objetos manualmente en diferentes partes del sistema, una fábrica se encarga de decidir qué objeto crear según la necesidad.

Comprendí que este patrón ayuda a mantener el código más organizado y facilita agregar nuevas funcionalidades sin modificar demasiadas clases existentes.

## Aplicación en el Sistema de Multas

En el sistema de multas puede utilizarse para generar diferentes tipos de reportes:

- Reporte de multas pendientes
- Reporte de multas pagadas
- Reporte histórico
- Reporte por placa

## Ejemplo en Python

```python
class Reporte:
    def generar(self):
        pass

class ReportePendientes(Reporte):
    def generar(self):
        return "Generando reporte de multas pendientes"

class ReportePagadas(Reporte):
    def generar(self):
        return "Generando reporte de multas pagadas"

class ReporteFactory:
    def crear_reporte(self, tipo):
        if tipo == "pendientes":
            return ReportePendientes()
        elif tipo == "pagadas":
            return ReportePagadas()

factory = ReporteFactory()

reporte = factory.crear_reporte("pendientes")
print(reporte.generar())
```

---

# 2. Abstract Builder

Abstract Builder es una forma de organizar la construcción de objetos utilizando una estructura abstracta. Comprendí que este patrón ayuda cuando diferentes objetos comparten el mismo proceso de construcción, pero necesitan configuraciones distintas.

En lugar de crear objetos directamente, se define una plantilla general que luego las clases específicas completan según las necesidades del sistema.

##  Aplicación en el Sistema de Multas

Puede utilizarse para construir diferentes paneles del sistema:

- Panel de administrador
- Panel de agente de tránsito
- Panel de usuario

Aunque todos los paneles comparten elementos similares, cada uno posee diferentes permisos y funcionalidades.

##  Ejemplo en Python

```python
from abc import ABC, abstractmethod

class PanelAbstracto(ABC):

    @abstractmethod
    def crear_menu(self):
        pass

    @abstractmethod
    def crear_permisos(self):
        pass

class PanelAdministrador(PanelAbstracto):

    def crear_menu(self):
        return "Menú completo de administración"

    def crear_permisos(self):
        return "Todos los permisos habilitados"

class PanelUsuario(PanelAbstracto):

    def crear_menu(self):
        return "Menú básico de usuario"

    def crear_permisos(self):
        return "Permisos limitados"

admin = PanelAdministrador()

print(admin.crear_menu())
print(admin.crear_permisos())
```

---

# 3. Builder

Con base a la investigación realizada llegué a la conslusión que Builder sirve para crear objetos complejos organizando cada parte paso a paso, lo que ayuda a mantener el código más limpio y entendible.

Este patrón resulta útil cuando un objeto contiene muchos atributos y configuraciones.

## Aplicación en el Sistema de Multas

La creación de multas contiene múltiples datos:

- placa
- fecha
- descripción
- monto
- mora
- descuento
- estado

Builder permitiría construir cada multa paso a paso y mantener el código más organizado.

## Ejemplo en Python

```python
class MultaBuilder:
    def __init__(self):
        self.multa = {}

    def agregar_placa(self, placa):
        self.multa["placa"] = placa
        return self

    def agregar_descripcion(self, descripcion):
        self.multa["descripcion"] = descripcion
        return self

    def agregar_monto(self, monto):
        self.multa["monto"] = monto
        return self

    def agregar_estado(self):
        self.multa["estado"] = "pendiente"
        return self

    def construir(self):
        return self.multa

multa = (
    MultaBuilder()
    .agregar_placa("P123ABC")
    .agregar_descripcion("Exceso de velocidad")
    .agregar_monto(500)
    .agregar_estado()
    .construir()
)

print(multa)
```

---

# 4. Prototype

Prototype ayuda a reutilizar configuraciones ya creadas mediante copias de objetos existentes.

Este patrón resulta útil cuando varios objetos poseen configuraciones similares y no es conveniente volver a crearlos desde cero.

## Aplicación en el Sistema de Multas

Puede utilizarse para duplicar configuraciones de reportes o filtros frecuentes.

## Ejemplo en Python

```python
import copy

reporte_base = {
    "tipo": "multas_pagadas",
    "formato": "PDF",
    "filtros": ["fecha", "estado"]
}

nuevo_reporte = copy.deepcopy(reporte_base)

nuevo_reporte["mes"] = "Mayo"

print(nuevo_reporte)
```

### Beneficios en el Proyecto

- Reutiliza configuraciones
- Reduce código repetido
- Mejora el mantenimiento del sistema

---

# 5. Singleton

Singleton garantiza que exista una única instancia de una clase dentro de la aplicación.

Comprendí que este patrón es útil para manejar configuraciones globales o conexiones compartidas dentro del sistema.

## Aplicación en el Sistema de Multas

Puede utilizarse para manejar la conexión y configuración de la base de datos.

## Ejemplo en Python

```python
class ConexionDB:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
            cls._instancia.url = "sqlite:///multas.db"
        return cls._instancia

db1 = ConexionDB()
db2 = ConexionDB()

print(db1 == db2)
```

---

# 6. Adapter

Comprendí que Adapter funciona como un intermediario entre dos sistemas que no fueron diseñados para trabajar juntos, permitiendo conectarlos sin modificar completamente el código original.

## Aplicación en el Sistema de Multas

Puede utilizarse para:

- Integrar pagos en línea
- Conectar APIs municipales
- Integrar servicios externos de consulta vehicular

## Ejemplo en Python

```python
class PagoExterno:
    def realizar_pago(self, datos):
        return "Pago realizado"

class AdaptadorPago:
    def __init__(self):
        self.servicio = PagoExterno()

    def pagar_multa(self, multa):
        datos = {
            "id": multa["id"],
            "monto": multa["monto"]
        }

        return self.servicio.realizar_pago(datos)

multa = {
    "id": 1,
    "monto": 750
}

adaptador = AdaptadorPago()

print(adaptador.pagar_multa(multa))
```

---

# 7. Bridge

Comprendí que Bridge ayuda a separar la lógica principal de una funcionalidad de la forma en que esta se implementa, permitiendo trabajar ambas partes por separado.

## Aplicación en el Sistema de Multas

Puede utilizarse en:

- Reportes PDF
- Reportes Excel
- Reportes CSV

## Ejemplo en Python

```python
class ExportadorPDF:
    def exportar(self, datos):
        return "Exportando PDF"

class ExportadorExcel:
    def exportar(self, datos):
        return "Exportando Excel"

class Reporte:
    def __init__(self, exportador):
        self.exportador = exportador

    def generar(self, datos):
        return self.exportador.exportar(datos)

reporte = Reporte(ExportadorPDF())

print(reporte.generar("datos"))
```

---

# 8. Composite

Composite permite trabajar con objetos individuales y grupos de objetos de la misma manera.

Comprendí que este patrón es útil para manejar estructuras jerárquicas dentro del sistema.

## Aplicación en el Sistema de Multas

Puede aplicarse al menú administrativo del sistema.

## Ejemplo en Python

```python
class Menu:
    def __init__(self, nombre):
        self.nombre = nombre
        self.opciones = []

    def agregar(self, opcion):
        self.opciones.append(opcion)

    def mostrar(self):
        print(self.nombre)

        for opcion in self.opciones:
            print("-", opcion.nombre)

menu_admin = Menu("Administración")

menu_multas = Menu("Multas")
menu_reportes = Menu("Reportes")

menu_admin.agregar(menu_multas)
menu_admin.agregar(menu_reportes)

menu_admin.mostrar()
```

---

# Aplicación de los Patrones en el Proyecto de Software

Después de analizar los diferentes patrones de diseño, considero que varios pueden aplicarse al sistema de multas desarrollado, ya que el proyecto cuenta con módulos administrativos, reportes, pagos, manejo de usuarios y conexión con base de datos.

Los patrones que podrían aportar mayor organización y mantenimiento al sistema son los siguientes:

---

## Factory Method

Puede utilizarse para generar diferentes tipos de reportes dentro del sistema.

Por ejemplo:

- Reporte de multas pendientes
- Reporte de multas pagadas
- Reporte histórico
- Reporte por vehículo

Este patrón ayudaría a crear cada reporte sin depender directamente de una sola clase, permitiendo agregar nuevos reportes en el futuro sin modificar demasiado código.

---

## Builder

Se puede aplicar en la construcción de multas, debido a que una multa contiene múltiples datos:

- placa
- fecha
- descripción
- monto
- mora
- descuento
- estado

Builder permitiría construir cada multa paso a paso y mantener el código más ordenado.

---

## Singleton

Este patrón sería útil para manejar la conexión a la base de datos del sistema.

Debido a que toda la aplicación utiliza la misma base de datos, resulta conveniente tener una única instancia compartida para evitar conexiones innecesarias y mejorar el control del sistema.

---

## Adapter

Podría utilizarse si el sistema necesita integrarse con servicios externos.

Por ejemplo:

- plataformas de pago en línea
- APIs municipales
- servicios externos de consulta vehicular

Adapter ayudaría a conectar estos servicios sin modificar la lógica principal del sistema.

---

## Bridge

Bridge puede utilizarse en el módulo de reportes.

Por ejemplo, el sistema podría generar reportes en:

- PDF
- Excel
- CSV

El patrón permitiría separar la lógica del reporte del formato de exportación.

---

## Composite

Este patrón sería útil en los menús administrativos del sistema.

Por ejemplo:

- Administración
  - Usuarios
  - Vehículos
  - Multas
  - Reportes

Esto permitiría manejar estructuras jerárquicas de manera más organizada.

---

## Prototype

Puede utilizarse para duplicar configuraciones frecuentes de reportes o filtros utilizados constantemente por los administradores.

Esto evitaría volver a configurar opciones repetitivas.

---

# Conclusión

Los patrones de diseño representan una herramienta importante para mejorar la organización y mantenimiento del software. Durante esta investigación comprendí que cada patrón resuelve problemas específicos dentro del desarrollo de aplicaciones.

En el caso del sistema de multas desarrollado, varios patrones como Builder, Singleton, Factory Method y Adapter podrían aportar una mejor estructura al proyecto, facilitando futuras mejoras y reduciendo la complejidad del código.

Además, el uso de estos patrones permitiría que el sistema sea más escalable, reutilizable y fácil de mantener conforme se agreguen nuevas funcionalidades.
