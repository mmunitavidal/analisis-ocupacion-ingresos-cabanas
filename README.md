# Análisis de Ocupación e Ingresos en Cabañas Las Terrazas

## Descripción del proyecto

Este proyecto analiza una base anonimizada de reservas de **Cabañas Las Terrazas** para evaluar ocupación, ingresos y desempeño comercial durante **enero y febrero de 2026**.

El análisis transforma registros operativos en indicadores de negocio que permiten responder preguntas clave sobre demanda, capacidad utilizada, comportamiento de pago y desempeño por cabaña. El objetivo es generar insights accionables para apoyar decisiones de gestión, revenue y planificación comercial.

El proyecto se alinea con mi experiencia como **Analista de Datos en Cabañas Las Terrazas**, donde trabajé con análisis de ingresos, flujo de caja, reservas, ocupación y reportes operativos para la toma de decisiones estratégicas.

---

## Objetivo

- Medir el desempeño comercial y operativo del negocio en temporada alta.
- Comparar el comportamiento de la demanda entre enero y febrero de 2026.
- Analizar ingresos, estadías, pagos y ocupación estimada.
- Identificar oportunidades para pricing, promociones y seguimiento comercial.
- Proponer recomendaciones accionables de negocio.

---

## ¿Por qué se analizaron enero y febrero de 2026?

Se seleccionaron **enero y febrero de 2026** porque corresponden al periodo de **temporada alta**, cuando el negocio enfrenta su mayor nivel de demanda y presión operativa.

Este recorte permite:
- observar el comportamiento de la ocupación en el momento más estratégico del negocio;
- medir cómo cambian ingresos y duración de estadías en meses de alta demanda;
- extraer insights útiles para futuras acciones comerciales en periodos de menor ocupación.

Además, el análisis considera reservas que intersectan enero y febrero, incluso si algunas estadías comenzaron el **31 de diciembre de 2025** o terminaron en **marzo de 2026**, con el fin de estimar correctamente la ocupación por noche.

---

## Herramientas y librerías

- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook
- openpyxl

---

## Metodología

1. **Carga y validación de datos**
   - revisión de estructura y tipos de datos;
   - detección de columnas sensibles y vacías.

2. **Anonimización de la base**
   - eliminación de nombres, teléfonos y texto libre;
   - preparación de una base pública apta para GitHub.

3. **Preparación de variables**
   - conversión de fechas;
   - estandarización de variables monetarias;
   - creación de variables temporales y de pago.

4. **Construcción de KPIs**
   - reservas;
   - ingresos;
   - ticket promedio;
   - estadía promedio;
   - ocupación estimada;
   - métodos de pago;
   - desempeño por cabaña.

5. **Análisis exploratorio con foco de negocio**
   - comparación entre meses;
   - análisis de ingresos y ocupación;
   - identificación de oportunidades comerciales.

---

## Resultados principales

- La base analítica anonimizada contiene **290 reservas** que intersectan el periodo analizado.
- El negocio operó con **18 cabañas** distintas en el conjunto de datos.
- En reservas con check-in en **enero de 2026** se registraron **131 reservas** e ingresos por **$23.951.764 CLP**.
- En reservas con check-in en **febrero de 2026** se registraron **146 reservas** e ingresos por **$30.923.000 CLP**.
- La **ocupación estimada por noche** aumentó de **41,6% en enero** a **69,2% en febrero**.
- Febrero también mostró un **ticket promedio** y una **estadía promedio** superiores a los de enero.
- La mayor parte de las reservas figura pagada, con baja proporción de saldos pendientes.
- Transferencia y efectivo destacan entre los métodos de pago más frecuentes.

---

## Recomendaciones de negocio

- Implementar un dashboard semanal de ocupación, reservas e ingresos.
- Aplicar una lógica básica de pricing según nivel de demanda.
- Diseñar promociones para cabañas o fechas con menor utilización.
- Monitorear desempeño por cabaña para detectar subutilización.
- Estandarizar el registro operativo para facilitar análisis y reportabilidad futura.

---

## Visualizaciones

### Ocupación estimada por mes

Esta visualización compara la ocupación estimada entre enero y febrero de 2026, permitiendo observar cómo cambia el uso de capacidad en temporada alta.

![Ocupación por mes](screenshots/ocupacion_por_mes.png)

### Ingresos por mes

Este gráfico compara los ingresos generados por las reservas con check-in en enero y febrero de 2026.

![Ingresos por mes](screenshots/ingresos_por_mes.png)

### Distribución de métodos de pago

Esta visualización resume los métodos de pago utilizados en las reservas, útil para entender el comportamiento transaccional del negocio.

![Métodos de pago](screenshots/metodos_pago.png)

### Ingresos por cabaña

Este gráfico muestra las cabañas con mayor contribución a los ingresos, permitiendo identificar diferencias de desempeño entre unidades.

![Ingresos por cabaña](screenshots/ingresos_por_cabana.png)

---

## Estructura del repositorio

```bash
analisis-ocupacion-ingresos-cabanas/
├── data/
│   ├── cabanas_las_terrazas_reservas_analitica.csv
│   └── diccionario_datos_cabanas_las_terrazas.md
├── notebooks/
│   └── analisis_ocupacion_ingresos_cabanas.ipynb
├── screenshots/
│   ├── ocupacion_por_mes.png
│   ├── ingresos_por_mes.png
│   ├── metodos_pago.png
│   └── ingresos_por_cabana.png
├── README.md
└── requirements.txt
```

---

## Nota sobre los datos

Para fines de portafolio, el proyecto utiliza una **base anonimizada**, eliminando nombres, teléfonos y cualquier identificador personal. La versión pública conserva el valor analítico sin comprometer privacidad ni información sensible.

---

## Próximos pasos

- incorporar más meses para estudiar estacionalidad;
- comparar semana vs. fin de semana;
- crear un dashboard en Power BI o Tableau;
- incorporar métricas de ingreso por noche disponible;
- incluir canal de adquisición para un análisis más orientado a marketing.
