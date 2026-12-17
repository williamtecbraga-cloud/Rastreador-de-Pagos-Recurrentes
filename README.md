# Rastreador de pagos recurrentes

Proyecto personal construido en diciembre de 2026. Los montos incluidos son datos de ejemplo.

## Qué hace
Muestra en un solo lugar las suscripciones y servicios recurrentes (renta, internet, streaming, seguro, luz, agua y más), con:

- Monto, frecuencia (mensual, bimestral, anual) y fecha del próximo cobro.
- Aviso visual cuando un pago vence en 3 días o menos, o ya venció.
- Equivalente mensual total, para presupuestar de un vistazo.
- Soporte para pagos fijos y variables (servicios).

## Cómo usarlo
Abre `index.html` en cualquier navegador. No necesita servidor ni instalación.

## Cómo actualizar los datos
Edita la lista `PAGOS` dentro de `index.html`: nombre, monto, frecuencia,
fecha del próximo cobro (`proximo`, formato AAAA-MM-DD), tipo y nota.

## Siguientes pasos
- [ ] Avisos automáticos unos días antes de cada cobro.
- [ ] Registrar historial de pagos realizados.
- [ ] Agregar pagos nuevos desde la interfaz, sin editar código.
