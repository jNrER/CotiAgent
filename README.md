# CotiAgent – Agente Inteligente para Cotizaciones

## Descripción

CotiAgent es un agente inteligente desarrollado como parte del Proyecto Integrador del Módulo 2 de IA Generativa.

La solución busca asistir al personal comercial de una empresa dedicada a la venta de herramientas y productos de construcción, automatizando parte del proceso de elaboración de cotizaciones.

Actualmente, este proceso puede requerir revisar manualmente el inventario interno, identificar productos faltantes, consultar catálogos de proveedores, comparar disponibilidad y precios, realizar cálculos y preparar un borrador de cotización.

CotiAgent centraliza estas tareas mediante un agente ReAct con herramientas personalizadas y memoria conversacional.

---

## Problema de negocio

Los clientes pueden enviar solicitudes de cotización con múltiples productos y cantidades.

El personal comercial debe:

- Revisar manualmente el inventario disponible.
- Determinar si existe stock suficiente.
- Consultar proveedores cuando falta stock.
- Revisar precios y disponibilidad.
- Calcular subtotales, IGV y total.
- Preparar un borrador de cotización.

Este proceso puede ser lento, repetitivo y propenso a errores, generando tiempos de respuesta elevados y una posible pérdida de oportunidades comerciales.

---

## Usuario objetivo

El usuario principal de CotiAgent es el personal interno encargado de elaborar cotizaciones.

El cliente externo realiza la solicitud, mientras que el personal comercial utiliza CotiAgent como herramienta de apoyo para preparar el borrador.

---

## Arquitectura

Se utiliza una arquitectura basada en agente debido a que el sistema necesita tomar decisiones dinámicas según la información disponible.

Flujo general:

```text
Cliente
   ↓
Personal de cotizaciones
   ↓
CotiAgent
   ↓
┌────────────────────┬────────────────────────┬─────────────────┐
│                    │                        │                 │
Supabase          CSV proveedores          Python           Memoria
Inventario        Catálogos periódicos     Cálculos         LangGraph
interno
│                    │                        │
└────────────────────┴───────────┬────────────┘
                                ↓
                      Borrador de cotización
                                ↓
                       Validación humana
```

El agente decide dinámicamente qué herramienta debe utilizar según cada producto solicitado.

---

## Tecnologías utilizadas

- Python
- Google Colab
- LangChain
- LangGraph
- OpenAI API
- Supabase
- PostgreSQL
- Pandas
- CSV

---

## Herramientas personalizadas

### `consultar_inventario`

Consulta el inventario interno almacenado en Supabase.

Permite obtener:

- Producto
- Marca
- Modelo
- Stock disponible
- Precio unitario
- Cantidad que puede atenderse internamente
- Cantidad faltante
- Subtotal interno

### `buscar_proveedores`

Consulta un catálogo periódico de proveedores almacenado en formato CSV.

La herramienta evalúa:

- Proveedor
- Marca
- Modelo
- Stock reportado
- Precio
- Plazo de entrega
- Fecha de actualización
- Vigencia de la oferta

La información de proveedores no se considera stock en tiempo real.

### `calcular_cotizacion`

Realiza los cálculos matemáticos mediante Python.

Calcula:

- Subtotal sin IGV
- IGV
- Total

Los cálculos no son realizados directamente por el modelo de lenguaje.

---

## Memoria conversacional

CotiAgent utiliza `MemorySaver` de LangGraph junto con un `thread_id`.

Esto permite mantener el contexto de una conversación.

Ejemplo:

```text
Usuario:
Cotiza 8 rotomartillos Makita HR2470.

Usuario:
Ahora aumenta los rotomartillos a 12 unidades.
```

El agente conserva el contexto anterior y puede recalcular la solicitud sin que el usuario tenga que repetir toda la información.

---

## Controles implementados

CotiAgent incluye controles básicos para reducir errores:

- Validación de cantidades.
- Manejo de errores en las herramientas.
- Control de consultas fuera del dominio.
- No inventar productos, precios o proveedores.
- Verificación de vigencia de información de proveedores.
- Identificación de alternativas de marca o modelo.
- No realizar compras automáticamente.
- No enviar cotizaciones comerciales definitivas.
- Validación humana antes de utilizar el borrador.

Toda respuesta comercial finaliza indicando:

```text
Borrador sujeto a validación del responsable comercial.
```

---

## Principio de mínima complejidad

Para el MVP se evitó agregar componentes que no eran necesarios.

No se utilizaron:

- Multiagentes
- RAG
- Dispatcher
- Workflow independiente
- Scraping web
- Integración automática con correo
- Compra automática
- Frontend

El agente únicamente utiliza los componentes necesarios para resolver el problema planteado.

---

## Estructura del repositorio

```text
CotiAgent/
│
├── CotiAgent_Proyecto_Integrador.ipynb
├── catalogo_proveedores_cotiagent_v2.csv
├── README.md
└── .gitignore
```

---

## Ejecución

### 1. Abrir el notebook

Abrir:

```text
CotiAgent_Proyecto_Integrador.ipynb
```

en Google Colab.

### 2. Instalar dependencias

El notebook instala las principales librerías necesarias:

```python
!pip install -q -U "langchain[openai]" langgraph supabase
```

### 3. Configurar OpenAI

Se requiere una API Key de OpenAI.

El notebook utiliza el archivo:

```text
api_key.txt
```

Este archivo no debe subirse al repositorio.

### 4. Configurar Supabase

Se requiere:

- Project URL
- Publishable Key

Estos valores se ingresan durante la ejecución del notebook.

### 5. Cargar catálogo de proveedores

El notebook utiliza:

```text
catalogo_proveedores_cotiagent_v2.csv
```

como fuente periódica de información externa.

### 6. Ejecutar las celdas

Ejecutar el notebook de forma secuencial hasta crear el agente y realizar las pruebas.

---

## Ejemplo de interacción

```text
Necesito preparar un borrador de cotización para:

- 10 taladros percutores Bosch GSB 13 RE
- 8 rotomartillos Makita HR2470

Incluye IGV.
```

CotiAgent analiza cada producto, consulta inventario, identifica faltantes, busca proveedores cuando corresponde y genera un borrador sujeto a validación.

---

## Limitaciones

La versión actual presenta las siguientes limitaciones:

- El stock de proveedores no se consulta en tiempo real.
- Los catálogos externos deben actualizarse periódicamente.
- No existe integración automática con correo electrónico.
- No se realizan compras.
- La cotización requiere validación humana.
- La memoria es temporal mientras se ejecuta el notebook.

---

## Mejoras futuras

Como evolución del proyecto se podría incorporar:

- Integración con correo electrónico.
- API directa con proveedores.
- Actualización automática de catálogos.
- Persistencia de conversaciones.
- Frontend para usuarios comerciales.
- LangSmith para trazabilidad y observabilidad.
- Registro histórico de cotizaciones.
- Autenticación de usuarios.

---

## Autor

Proyecto desarrollado como parte del curso de Especialización en IA Generativa.

## Estado del proyecto

MVP funcional.
