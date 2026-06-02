# Feature Specification: Commercial Inventory System

**Feature Branch**: `001-commercial-inventory`

**Created**: 2026-06-02

**Status**: Draft

**Input**: User description: "Sistema web de gestión comercial e inventario para una PyME con aproximadamente 700 productos."

## User Scenarios & Testing (mandatory)

### User Story 1 - Product Management (Priority: P1)

Como administrador, quiero gestionar productos (alta, baja, modificación, consulta) para mantener actualizada la oferta de la empresa.

**Why this priority**: Los productos son la base del sistema; sin ellos no se pueden registrar movimientos ni generar reportes.

**Independent Test**: Se puede verificar creando, modificando y desactivando un producto, confirmando que los cambios persisten y se reflejan en consultas.

**Acceptance Scenarios**:

1. **Given** el sistema está vacío, **When** creo un producto con código interno único, nombre y descripción, **Then** el producto queda activo y disponible para consultas
2. **Given** existe un producto activo, **When** lo marco como inactivo, **Then** ya no aparece en listados de productos disponibles pero mantiene su historial
3. **Given** existen múltiples productos, **When** los consulto con filtros por categoría o estado, **Then** se muestra únicamente el subconjunto filtrado

---

### User Story 2 - Movement Registration (Priority: P2)

Como administrador, quiero registrar movimientos de compra, venta mayorista, venta minorista, ajuste y existencia inicial para llevar el control de inventario.

**Why this priority**: Los movimientos son la fuente única de verdad del sistema; todo el cálculo de stock y métricas depende de ellos.

**Independent Test**: Se puede verificar registrando diferentes tipos de movimiento y comprobando que el stock se calcula correctamente y las cotizaciones quedan almacenadas.

**Acceptance Scenarios**:

1. **Given** existe un producto sin stock, **When** registro una compra o existencia inicial, **Then** el stock del producto aumenta según la cantidad registrada
2. **Given** existe un producto con stock disponible, **When** registro una venta mayorista o minorista, **Then** el stock disminuye y se guardan precios y cotizaciones del momento
3. **Given** existe un producto con stock registrado, **When** registro un ajuste negativo por pérdida, **Then** el stock disminuye y queda registrado el motivo en observaciones

---

### User Story 3 - Dashboard and Reports (Priority: P3)

Como administrador, quiero visualizar indicadores y generar reportes para tomar decisiones comerciales informadas.

**Why this priority**: El sistema debe permitir reemplazar las hojas de cálculo, proporcionando métricas actualizadas sin procesamiento manual.

**Independent Test**: Se puede verificar accediendo al dashboard y generando reportes filtrados por fechas, comparando resultados con datos esperados.

**Acceptance Scenarios**:

1. **Given** existen movimientos de ventas en el mes actual, **When** accedo al dashboard, **Then** veo ventas del día, ventas del mes y productos más vendidos
2. **Given** existen movimientos de diferentes tipos, **When** genero un reporte de movimientos filtrado por fechas, **Then** se muestra únicamente la información del período seleccionado
3. **Given** existen ventas mayoristas y minoristas, **When** consulto la comparación, **Then** veo la diferencia de ingresos y rentabilidad entre ambos canales

---

### Edge Cases

- What happens when se intenta registrar una venta sin stock suficiente?
- How does system handle cambios de cotización futura que no afectan movimientos históricos?
- What happens when se intenta crear un producto con código interno duplicado?

## Requirements (mandatory)

### Functional Requirements

- **FR-001**: System MUST permitir CRUD completo de productos con código interno único
- **FR-002**: System MUST permitir registro de movimientos de compra, venta mayorista, venta minorista, ajuste y existencia inicial
- **FR-003**: System MUST calcular stock automáticamente a partir de movimientos sin permitir modificación manual
- **FR-004**: System MUST almacenar cotizaciones utilizadas en cada movimiento para preservar consistencia histórica
- **FR-005**: System MUST mostrar dashboard con ventas del día, ventas del mes, compras del mes, productos más vendidos y stock crítico
- **FR-006**: System MUST generar reportes de movimientos, compras, ventas, inventario y rentabilidad con filtrado por fechas
- **FR-007**: System MUST permitir configurar porcentajes de impuesto/comisión sin modificar código fuente
- **FR-008**: System MUST estar completamente en español

### Key Entities (include if feature involves data)

- **Product**: Representa un artículo comercializable con código interno, nombre, descripción, categoría, estado y precios asociados
- **Movement**: Registro de transacción que afecta el inventario, con tipo, cantidad, precios, cotizaciones y totales calculados
- **Quote**: Cotización de precio/impuesto utilizada en un movimiento, con valor y fecha de aplicación
- **Category**: Agrupación lógica de productos para organización y reportes

## Success Criteria (mandatory)

### Measurable Outcomes

- **SC-001**: Users can registrar operaciones comerciales completas en menos de 30 segundos cada una
- **SC-002**: System calcula stock correctamente para todos los productos basándose exclusivamente en movimientos registrados
- **SC-003**: Dashboard actualiza métricas en menos de 2 segundos con dataset de 700 productos y 10,000 movimientos
- **SC-004**: Reportes se generan en menos de 5 segundos con filtros por fechas aplicados

## Assumptions

- Users have experiencia básica con sistemas web de gestión
- Mobile support está fuera de alcance para la versión 1 (solo versión responsive web)
- Existing cotizaciones manuales serán usadas como punto de partida antes de integración automática
- La integración con lector de códigos de barras será implementada en futura versión
- Facturación electrónica ARCA no es requerida en esta versión inicial