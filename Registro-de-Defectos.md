<html><body>
<!--StartFragment--><h2 dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:4pt;" id="docs-internal-guid-a3532aa7-7fff-5bce-7884-7f690f2d5809"><span style="font-size:17pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Registro de Defectos (Defect Log)</span></h2><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:10pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Registro y seguimiento de los errores encontrados durante la ejecución de las pruebas.</span></p><div dir="ltr" style="margin-left:-48pt;" align="left">
ID Defecto | Fecha Reporte | Descripción del Defecto | Módulo Afectado | Severidad | Responsable de la Corrección | Fecha Estimada de Solución | Estado
-- | -- | -- | -- | -- | -- | -- | --
D-LOG-001 | 05/06/2026 | El sistema permite múltiples intentos de inicio de sesión sin bloqueo temporal, aumentando el riesgo de acceso no autorizado. | Login / Seguridad | Alta | Desarrollador Backend | 08/06/2026 | Resuelto
D-USR-002 | 06/06/2026 | Se permite registrar usuarios con correos electrónicos duplicados bajo determinadas condiciones. | Gestión de Usuarios | Alta | Desarrollador Backend | 09/06/2025 | Resuelto
D-CLI-003 | 06/06/2026 | El sistema no valida correctamente la longitud del número de documento del cliente. | Gestión de Clientes | Media | Desarrollador Frontend | 10/06/2026 | Cerrado
D-CAT-004 | 07/06/2026 | Las categorías eliminadas siguen apareciendo en algunas listas desplegables hasta actualizar la página. | Categorías | Media | Desarrollador Frontend | 11/06/2026 | Resuelto
D-PROD-005 | 08/06/2026 | Se detectó inconsistencia en la actualización del stock después de editar un producto. | Productos / Inventario | Alta | Desarrollador Backend | 12/06/2026 | Resuelto
D-PROD-006 | 08/06/2026 | El sistema permite ingresar cantidades negativas durante la edición manual del inventario. | Inventario | Alta | Desarrollador Backend | 12/06/2026 | Cerrado
D-FAC-007 | 08/06/2026 | Error en el cálculo del total cuando se agregan múltiples productos de la misma categoría. | Facturación | Alta | Desarrollador Backend | 13/06/2026 | Resuelto
D-FAC-008 | 09/06/2026 | La factura no muestra correctamente el nombre completo del cliente en la vista previa. | Facturación | Media | Desarrollador Frontend | 13/06/2026 | Cerrado
D-REP-009 | 09/06/2026 | Los reportes de inventario presentan tiempos de carga superiores a 5 segundos con más de 100 registros. | Reportes | Media | DBA | 14/06/2026 | Resuelto
D-UI-010 | 10/06/2026 | Desalineación de botones en dispositivos móviles con resolución inferior a 768px. | Interfaz de Usuario | Baja | Desarrollador Frontend | 15/06/2026 | Cerrado

</div><br /><!--EndFragment-->
</body>
</html>