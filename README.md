# SGAT — Sistema de Gestión de Activos Tecnológicos

**Organización:** TechSolutions CyberSec S.A.  
**Curso:** BISV-24 Ingeniería de Software II — Universidad San Marcos  
**Período:** III Cuatrimestre 2026  

---

## Descripción del Proyecto

El **Sistema de Gestión de Activos Tecnológicos (SGAT)** es una solución web diseñada para centralizar el control, la trazabilidad, la custodia y el ciclo de vida de los activos informáticos (hardware y licencias) de **TechSolutions CyberSec S.A.**, atendiendo colaboradores bajo modalidades presencial, híbrida y remota.

El sistema resuelve las brechas operativas derivadas del uso manual de hojas de cálculo, incorporando controles de seguridad de la información (RBAC, bitácora inalterable de auditoría, borrado lógico y validación obligatoria de borrado seguro en bajas) alineados con buenas prácticas de ITIL e Ingeniería de Software.

---

## Funcionalidades Principales (Trazabilidad RF / CU)

- **Control de Acceso Basado en Roles (RBAC — `RF-01`):** Vistas y permisos diferenciados para *Administrador de TI*, *Técnico de Soporte*, *Colaborador* y *Auditor / Gerencia*.
- **Inventario Centralizado (`CU-01` / `RF-02`, `RF-03`):** Alta de activos tecnológicos con validación de unicidad de código patrimonial y número de serie, además de búsqueda y filtrado en tiempo real.
- **Asignaciones, Préstamos y Devoluciones (`CU-02` / `RF-04`, `RF-05`, `RF-06`):** Formalización de entregas permanentes o préstamos temporales con fecha estimada de retorno, generación automática de **Acta Digital de Custodia**, confirmación de recepción por el colaborador y registro de devoluciones.
- **Mantenimiento y Alertas de Garantía (`CU-03` / `RF-07`, `RF-08`):** Bitácora técnica de mantenimientos preventivos y correctivos con validación automática de vigencia de garantía con el proveedor y alertas preventivas de vencimiento a 30 días.
- **Gestión de Bajas y Borrado Seguro (`CU-04` / `RF-09`):** Control estricto que bloquea la baja de activos asignados o sin constancia adjunta de borrado seguro, conservando la trazabilidad histórica mediante borrado lógico.
- **Dashboard, Reportes y Auditoría (`CU-05` / `RF-10`, `RNF-01`):** Indicadores KPI en tiempo real, exportación de reportes consolidados en formato CSV/Excel e impresión/PDF, y registro automático de eventos en bitácora de auditoría.

---

## Estructura del Repositorio

```text
sgat-techsolutions/
├── index.html                  # Prototipo funcional web del sistema SGAT
├── README.md                   # Documentación general y guía de ejecución
├── database/
│   └── schema_sgat.sql         # Modelo relacional normalizado en 3FN (DDL)
└── docs/
    ├── Avance1_SGAT.pdf        # Caracterización de la organización y proceso As-Is
    ├── Avance2_SGAT.pdf        # Ingeniería de requerimientos, UML y trazabilidad
    └── Avance3_SGAT.pdf        # Diseño, arquitectura, estimación y riesgos
