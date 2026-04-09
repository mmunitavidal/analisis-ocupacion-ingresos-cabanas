# Diccionario de datos — Cabañas Las Terrazas

## Archivo
`cabanas_las_terrazas_reservas_analitica.csv`

## Descripción general
Base anonimizada de reservas utilizada para el proyecto de análisis de ocupación e ingresos de Cabañas Las Terrazas.
Se eliminaron nombres, teléfonos y campos de texto libre para proteger datos personales.

## Variables

- `reserva_id`: identificador anónimo único de la reserva.
- `cabana_id`: identificador de la cabaña asignada en la reserva.
- `fecha_check_in`: fecha de inicio de la estadía.
- `fecha_check_out`: fecha de término de la estadía.
- `n_personas`: número de personas hospedadas.
- `valor_por_noche_clp`: tarifa por noche en pesos chilenos.
- `n_noches`: número total de noches reservadas.
- `total_a_pagar_clp`: monto total de la reserva en pesos chilenos.
- `pagado`: indicador de pago según registro operativo.
- `modo_de_pago`: medio de pago registrado.
- `boleta_emitida`: indicador de emisión de boleta.
- `abono_clp`: monto abonado en pesos chilenos.
- `saldo_clp`: saldo pendiente en pesos chilenos.
- `mes_check_in`: mes del check-in en formato AAAA-MM.
- `dia_semana_check_in`: día de la semana del check-in.
- `es_fin_de_semana`: indica si el check-in ocurrió en viernes o sábado.
- `saldo_pendiente`: indica si la reserva presenta saldo pendiente.
- `porcentaje_pagado`: proporción pagada respecto del total de la reserva.

## Nota metodológica
La base incluye reservas que intersectan enero y febrero de 2026. Esto permite medir ocupación real por noche, incluso cuando algunas estadías comienzan el 31 de diciembre de 2025 o terminan en marzo de 2026.
