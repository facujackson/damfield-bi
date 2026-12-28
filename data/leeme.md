# Brief — SportClub Funes (Estancia Damfield)

Idioma: español (Argentina). Moneda: ARS. Datos al 28/12/2026. Primera venta: 26/07/2023.

## Qué necesito
Leer `datos_agregados_semanal_mensual_2026-12-28.xlsx` y completar tableros con: facturación, cobros, socios activos, altas y bajas. **Semanal** (hojas "Semanal", semanas lunes-domingo) y **mensual** (hoja "Mensual"). Al cierre de cada mes se consolida y se compara con el año anterior.

## Definiciones (no reinterpretar)
- **Facturación Bruta** = total pago de facturas emitidas + ajuste cadena (cobro emparejado, o mín. $9.500 × duración del plan) + notas de crédito (negativas).
- **Facturas emitidas**: por fecha de factura, sin notas de crédito. Las anuladas por una NC cuentan en `fact_anuladas_por_NC`.
- **Cobros aprobados / Cobros Bruto**: por fecha de aprobación; bruto = lo que pagó el socio.
- **Socios Activos (membresías)** = facturas del mes (sin NC ni anuladas) + planes multi-mes (3/6/12) vigentes. Solo mensual. Cuenta membresías, no DNIs.
- **Socios Únicos del Mes** = pagos aprobados que cubren el mes + multi-mes vigentes, sin deduplicar por DNI.
- **Bajas por mora** = Bajas Automáticas (inactivo) por fecha límite de acceso; mayormente pagadores en efectivo.
- **Altas / Bajas**: por fecha de alta / inactivación.

## Cuidados
- El mes en curso es parcial. Las facturas llegan 1–2 días después que los cobros.
- Sep-2026 tiene 654 bajas por una limpieza masiva (≈570 en un día); no es tendencia.
- Altas y bajas vienen de reportes tipo "foto", no de un log: pueden haber pequeñas diferencias con el sistema.
- Si algo no coincide con estas definiciones, avisar antes de corregir.
- Hay una pregunta abierta: la fuente de las facturas (Odoo vs. reporte "Facturas" de BuenClub).

## Fuera de alcance
Esta planilla no tiene datos personales (DNI, mails, celulares). No pedir ni usar credenciales.
