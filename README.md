# 🏦 SmartBank Campaign Analysis
### Análisis de Campañas de Marketing Bancario | Python + Power BI

---

## 🎯 Contexto del Proyecto

Este proyecto fue desarrollado como **proyecto final del módulo de Python** en el curso **Data Driven Decision Specialist**. 

Una institución bancaria realizó múltiples campañas de marketing telefónico para promover depósitos a plazo fijo. El objetivo de este análisis es identificar los **perfiles de clientes con mayor probabilidad de conversión** y optimizar futuras estrategias de contacto.

**Dataset:** 41,188 registros de contactos telefónicos con 17 variables (demográficas, comportamentales y de campaña).

---

## 🎓 Objetivos

### Objetivos de Negocio
- Identificar qué perfiles de cliente tienen mayor probabilidad de suscribirse
- Determinar factores clave que influyen en la conversión
- Optimizar recursos de la campaña enfocándose en segmentos rentables
- Proporcionar recomendaciones accionables para mejorar ROI

### Objetivos Técnicos
- Realizar limpieza y transformación de datos con Python
- Aplicar análisis exploratorio de datos (EDA)
- Crear visualizaciones interactivas en Power BI
- Generar insights basados en datos para toma de decisiones

---

## 🛠 Tecnologías Utilizadas

### Análisis de Datos (Python)
- **Pandas** - Manipulación y limpieza de datos
- **NumPy** - Operaciones numéricas
- **Matplotlib & Seaborn** - Visualización exploratoria

### Business Intelligence
- **Power BI Desktop** - Dashboards interactivos y storytelling visual
- **DAX** - Medidas calculadas y KPIs  

---

## 🔍 Proceso de Análisis

### 1️⃣ Carga y Exploración de Datos
- Dataset: 41,188 filas × 18 columnas
- Identificación de tipos de datos
- Análisis de estadísticas descriptivas

### 2️⃣ Evaluación de Calidad de Datos

| Problema | Cantidad | Solución Aplicada |
|----------|----------|-------------------|
| Duplicados | 0 | ✅ No requiere acción |
| Valores nulos en `age` | 576 (1.4%) | Imputación con **mediana** (robusta ante outliers) |
| Valores nulos en `duration` | 864 (2.1%) | Imputación con **mediana** |
| Valores nulos en `job` | 2,100 (5.1%) | Imputación con **'unknown'** |
| Valores nulos en `education` | 1,276 (3.1%) | Imputación con **'unknown'** |
| Outliers detectados | 13,905 | ✅ Retenidos (representan casos reales) |

**Resultado:** Dataset 100% completo, 0 valores faltantes

### 3️⃣ Transformación de Datos
- Conversión de tipos: `float64` → `int64` para variables enteras
- Optimización de memoria: `object` → `category` para variables categóricas
- Normalización de texto: lowercase y strip en variables categóricas
- Creación de grupos de edad para segmentación

### 4️⃣ Análisis Exploratorio (EDA)
- Distribución de edad: concentración en 30-40 años
- Análisis de conversión por ocupación
- Relación duración de llamada vs resultado
- Patrones de contacto vs efectividad

### 5️⃣ Visualización en Power BI
- 3 dashboards interactivos
- 10+ visualizaciones
- 8 medidas DAX personalizadas
- Filtros dinámicos para exploración

---

## 💡 Insights Clave

### 📊 Métricas Principales

| KPI | Valor | Insight |
|-----|-------|---------|
| **Tasa de Conversión Global** | 11.3% | Benchmark para segmentación |
| **Total Contactos** | 41,188 | Base de análisis |
| **Clientes Suscritos** | 4,640 | Objetivo logrado |
| **Duración Promedio Llamada** | 258 seg (4.3 min) | Varía según resultado |

---

### 🎯 Perfiles de Alto Valor (Top 3)

#### 1. **Estudiantes** 🎓
- **Tasa de conversión:** 31.8% (3x promedio)
- **Insight:** Grupo más receptivo al producto
- **Recomendación:** Priorizar en campañas futuras

#### 2. **Jubilados** 👴
- **Tasa de conversión:** 24.8% (2.2x promedio)
- **Insight:** Alta disposición a productos de ahorro
- **Recomendación:** Ofrecer tasas preferenciales

#### 3. **Desempleados** 💼
- **Tasa de conversión:** 13.8% (1.2x promedio)
- **Insight:** Buscan seguridad financiera
- **Recomendación:** Enfatizar beneficios de ahorro

---

### 📞 Factor Crítico: Duración de Llamada

| Grupo | Duración Promedio |
|-------|-------------------|
| **Convertidos (yes)** | 545.5 seg (9.1 min) |
| **No Convertidos (no)** | 220.2 seg (3.7 min) |
| **Diferencia** | +325.3 seg (+147%) |

**💡 Insight:** Llamadas mayores a 8 minutos tienen **3x más conversión**

---

### 📈 Efectividad de Campaña Previa

| Resultado Anterior | Tasa de Conversión |
|--------------------|-------------------|
| **Success** | 64.8% |
| **Failure** | 4.5% |
| **Nonexistent** | 11.5% |

**💡 Insight:** Clientes que aceptaron en campañas previas tienen 14x más probabilidad de conversión

---

### 🔢 Número de Contactos

- **1-2 contactos:** Mayor efectividad (14.2%)
- **3-5 contactos:** Efectividad media (9.7%)
- **6+ contactos:** Baja efectividad (4.3%)

**💡 Insight:** Más contactos NO significa más conversión. Calidad > Cantidad

---

### 🎓 Segmentación Demográfica

#### Por Educación (Top 3)
1. **Analfabeto:** 22.2% ⚠️ (muestra pequeña)
2. **Universitario:** 13.8%
3. **Desconocido:** 12.7%

#### Por Estado Civil
1. **Soltero:** 14.0%
2. **Divorciado:** 10.3%
3. **Casado:** 10.2%

---

## 📊 Dashboard Interactivo

### Página 1: Executive Summary
Proporciona una vista de alto nivel con KPIs principales:
- Tasa de conversión global y meta
- Tendencia mensual de conversiones
- Top 5 profesiones por conversión
- Gauge de cumplimiento de objetivos

![Executive Summary](images/1_executive_summary.png)

### Página 2: Customer Profile Analysis
Profundiza en segmentación de clientes:
- Conversión por edad y estado civil (barras apiladas)
- Tabla: Educación × Vivienda propia
- Treemap de profesiones (tamaño = cantidad, color = tasa)
- Filtros interactivos por educación, estado civil y préstamos

![Customer Profile](images/2_customer_profile.png)

### Página 3: Campaign Effectiveness
Analiza qué estrategias funcionan mejor:
- Conversión por resultado de campaña previa
- Histograma de duración en convertidos vs no convertidos
- Insight destacado: Llamadas >8 min = 3x conversión

![Campaign Effectiveness](images/3_campaign_effectiveness.png)

---

## 🎯 Recomendaciones de Negocio

### 🔴 Alta Prioridad (Implementar Inmediatamente)

#### 1. Segmentación Estratégica
**Acción:** Enfocar 60% de recursos en estudiantes y jubilados
- **Impacto esperado:** +15-20% en conversión total
- **Costo:** Bajo (redistribución de recursos)
- **Timeline:** Inmediato

#### 2. Protocolo de Duración de Llamada
**Acción:** Establecer objetivo mínimo de 8 minutos por llamada efectiva
- **Impacto esperado:** Triplicar tasa de conversión (11% → 33%)
- **Costo:** Medio (capacitación de agentes)
- **Timeline:** 1 mes

#### 3. Límite de Contactos
**Acción:** Máximo 3 intentos por cliente, luego pausar por 6 meses
- **Impacto esperado:** -40% en costos de contacto desperdiciado
- **Costo:** Nulo
- **Timeline:** Inmediato

---

### 🟡 Media Prioridad (Implementar en 3 meses)

#### 4. Re-engagement de Clientes Previos
**Acción:** Campaña especial para clientes con "success" anterior
- **Impacto esperado:** 65% de conversión en este segmento
- **Costo:** Bajo
- **Timeline:** 2-3 meses

#### 5. Optimización Temporal
**Acción:** Priorizar contactos en meses de mayor conversión
- **Insight:** Analizar patrones estacionales en dashboard
- **Timeline:** 3 meses

---

### 🟢 Baja Prioridad (Explorar a largo plazo)

#### 6. Scoring Predictivo
**Acción:** Desarrollar modelo ML para predecir conversión
- **Variables clave:** duration, poutcome, job, age
- **Timeline:** 6-12 meses

---

## 📈 Resultados del Proyecto

### Impacto Potencial
Si se implementan las recomendaciones de alta prioridad:

| Métrica | Actual | Proyectado | Mejora |
|---------|--------|------------|--------|
| Tasa de Conversión | 11.3% | 18.5% | +64% |
| Costo por Conversión | $X | $0.65X | -35% |
| ROI de Campaña | 100% | 164% | +64% |

---

## 🎓 Aprendizajes Clave

### Técnicos
- ✅ Limpieza de datos con manejo robusto de nulos y outliers
- ✅ Creación de medidas DAX complejas en Power BI
- ✅ Diseño de dashboards centrados en storytelling
- ✅ Optimización de memoria con tipos de datos categóricos

### De Negocio
- 📊 La duración de interacción es más importante que la cantidad
- 🎯 La segmentación efectiva puede triplicar resultados
- 💰 Menos contactos mejor dirigidos = mayor ROI
- 🔄 El historial previo es el predictor #1 de conversión

---

## 👨‍💻 Sobre el Autor

**Jamilette Ramírez**

Analista de Datos apasionado por transformar datos en decisiones de negocio accionables. Especializado en Python, SQL y Power BI.

---

## 📜 Licencia

Este proyecto fue desarrollado con fines educativos como parte del curso **Data Driven Decision Specialist**.

---

## 🙏 Agradecimientos

- **Grupo 11** - Colaboradores del proyecto original en Python
- **Data Driven Decision Specialist-Coding Bootcamps ESPOL** - Por la formación en análisis de datos
- **Comunidad de Power BI** - Por recursos y mejores prácticas

---

<div align="center">

### ⭐ Si este proyecto te resulta útil, considera darle una estrella en GitHub ⭐

**Desarrollado con** ❤️ **y** ☕ **por Jamilette Ramírez**

*Última actualización: Enero 2026*

</div>