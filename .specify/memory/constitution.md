# Commercial Inventory System Constitution

## Purpose

Desarrollar un sistema de gestión comercial e inventario para una PyME que opera con ventas mayoristas y minoristas. El sistema centraliza productos, inventario, compras, ventas, precios, cotizaciones, métricas comerciales y rentabilidad, utilizando tecnologías open-source y manteniendo una arquitectura simple, escalable y mantenible.

## Core Principles

### I. Movimiento como fuente única de verdad

Toda información de stock, inventario, rentabilidad y métricas derivará de movimientos registrados. El stock no podrá modificarse manualmente. Los movimientos serán la fuente oficial para existencias, compras, ventas mayoristas, ventas minoristas y ajustes de inventario. Los cambios de negocio requieren tickets de seguimiento.

### II. Trazabilidad completa

Todo movimiento conservará fecha y hora, usuario responsable, producto, cantidad, tipo de movimiento, costos, precios y cotizaciones utilizadas. La información histórica nunca se alterará por cambios futuros de precios o cotizaciones.

### III. Arquitectura orientada a métricas

El sistema diseñará para responder preguntas de negocio sin procesamiento manual externo. Métricas obligatorias: ventas por período, ventas por producto, ventas por categoría, ventas por cliente, rentabilidad por producto, rentabilidad por categoría, comparación mayorista vs minorista, rotación de inventario, productos más vendidos y productos con bajo stock.

### IV. Soporte multimoneda

El sistema soportará operaciones en Pesos argentinos (ARS) y Dólares estadounidenses (USD). Las cotizaciones utilizadas en cada operación se almacenarán junto al movimiento para preservar la consistencia histórica.

### V. Precios dinámicos

El sistema permitirá definir precios base en USD y calcular precios en ARS usando cotizaciones configurables. Las fuentes de cotización estarán desacopladas de proveedores específicos para permitir futuras integraciones automáticas.

### VI. Configuración centralizada

Parámetros de negocio como porcentajes de comisión, impuestos, cotizaciones y reglas de precios se administrarán mediante configuración, nunca mediante código fuente.

### VII. Open Source First

Todas las tecnologías seleccionadas priorizarán software libre y open source. Stack preferido: PostgreSQL, Docker, Linux, Git, GitHub.

### VIII. API First

Toda lógica de negocio estará disponible mediante APIs internas bien definidas. Las interfaces de usuario no contendrán lógica crítica de negocio.

### IX. Seguridad y auditoría

Toda operación relevante quedará registrada. El sistema implementará autenticación, roles y permisos, auditoría de cambios e historial de operaciones.

### X. Simplicidad antes que complejidad

Las soluciones simples tendrán prioridad sobre arquitecturas complejas. No se implementarán tecnologías distribuidas, microservicios o componentes complejos sin necesidad demostrable.

## Initial Scope

Productos: CRUD de productos, categorías, códigos internos, código de barras (futuro), precios mayoristas, precios minoristas.

Movimientos: Compra, venta mayorista, venta minorista, ajuste de inventario.

Inventario: Stock calculado por movimientos, existencias por producto, historial de movimientos.

Cotizaciones: Cotización precio, cotización impuesto, configuración manual inicial, integración automática futura.

Reportes: Ventas, compras, inventario, rentabilidad.

Dashboard: Indicadores clave de negocio, productos más vendidos, rentabilidad, stock crítico.

## Future Scope

Lectura de códigos mediante dispositivos móviles, escaneo por cámara, integración con APIs de cotización, facturación electrónica ARCA, integraciones con marketplaces, integraciones con e-commerce, aplicación móvil.

## Governance

La Constitución prevalece sobre todas las prácticas. Las enmiendas requieren documentación, aprobación y plan de migración.

**Version**: 1.0.0 | **Ratified**: 2026-06-02 | **Last Amended**: 2026-06-02

<!--
SYNC IMPACT REPORT (2026-06-02)
- Version change: 0.0.0 (template) → 1.0.0
- Sections added: Initial Scope, Future Scope
- Templates verified: plan-template.md ✓, spec-template.md ✓, tasks-template.md ✓
-->