# MEMORIA DESCRIPTIVA

**PROYECTO:** REDISEÑO Y REINGENIERÍA DE LA RED DE DISTRIBUCIÓN ELÉCTRICA EN MEDIA Y BAJA TENSIÓN  
**UBICACIÓN:** URBANIZACIÓN "LA ARBOLEDA I", MUNICIPIO SAN RAFAEL DE CARVAJAL, ESTADO TRUJILLO  
**ÁREA DE INGENIERÍA:** POTENCIA Y REDES DE DISTRIBUCIÓN  

---

## 1. INTRODUCCIÓN Y ANTECEDENTES

El constante crecimiento poblacional y el incremento en la demanda de cargas inductivas residenciales y comerciales han afectado la calidad del servicio eléctrico en la Urbanización "La Arboleda I", ubicada en el Municipio San Rafael de Carvajal, Estado Trujillo. Actualmente, la comunidad comprende un total de 250 viviendas distribuidas en 7 sectores residenciales y comercios locales (destacando el Minimarket Alenca).

La red de distribución primaria actual es alimentada a través de un circuito a **13,8 kV** proveniente de la Subestación Valera I, con un recorrido que supera los 10 km de longitud. Esta condición, sumada a la sobrecarga de la transformación existente y a la presencia de colas extensas en baja tensión, ha provocado severas caídas de voltaje en las horas de máxima demanda (06:00 p.m. – 11:00 p.m.), afectando el 72% de los usuarios de la zona.

El presente proyecto plantea la reingeniería y reestructuración integral de la red de Media Tensión (MT) y Baja Tensión (BT), basándose en la normativa técnica venezolana vigente (CEN COVENIN 200, COVENIN 159 y criterios de diseño de CADAFE/CORPOELEC).

---

## 2. OBJETIVOS DEL PROYECTO

### 2.1. Objetivo General
Diseñar la propuesta de reingeniería de la red de distribución eléctrica en Media (13,8 kV) y Baja Tensión (120/240 V) para la Urbanización "La Arboleda I", garantizando un suministro confiable, continuo y dentro de los márgenes normativos de regulación de voltaje.

### 2.2. Objetivos Específicos
* Diagnosticar el estado actual de la infraestructura eléctrica, transformadores y niveles de carga por sector.
* Calcular la Demanda Máxima Diversificada (DMD) residencial y comercial aplicando los factores de coincidencia establecidos en el Código Eléctrico Nacional (COVENIN 200).
* Proponer la reestructuración de los circuitos secundarios mediante la redistribución y adición de puntos de transformación.
* Dimensionar los conductores de distribución primaria, secundaria y sistemas de protección contra sobrecorriente y sobretensión.
* Validar el comportamiento operativo de la red (perfil de voltaje y flujos de carga) mediante simulación en el software **ETAP**.

---

## 3. DIAGNÓSTICO SITUACIONAL Y EVALUACIÓN DE CAMPO

Del levantamiento físico y el análisis de la red existente se determinaron las siguientes problemáticas críticas:

1. **Sobrecarga Térmica en Transformación:** El Sector I (Calle 9B) posee un transformador monofásico de 50 kVA que alimenta a 36 viviendas más alumbrado público, registrando una demanda proyectada de $80,57\text{ kVA}$, equivalente a un **161,14% de su capacidad nominal**.
2. **Deficiencia en la Regulación de Voltaje:** Caídas de tensión por debajo del límite operativo permitido ($<114\text{ V}$) en las colas de las líneas secundarias, originando fallas en el arranque de equipos de aire acondicionado y refrigeración.
3. **Interferencia por Carga Comercial:** En el Sector III (Calles 7 y 8), las cargas inductivas de refrigeración comercial del Minimarket Alenca están conectadas al mismo banco de transformación residencial ($3 \times 75\text{ kVA}$), distorsionando el perfil de tensión e induciendo desbalancamiento de fases.
4. **Deterioro Físico de Infraestructura:** Corrosión severa en bases de postes tubulares de acero, retenidas dañadas y falta de pica y poda en corredores de líneas aéreas.

---

## 4. METODOLOGÍA Y CRITERIOS DE CÁLCULO

El dimensionamiento eléctrico se rigió por los lineamientos del **Código Eléctrico Nacional (COVENIN 200)**.

### 4.1. Estudio de Carga y Demanda Diversificada
La Demanda Diversificada ($D_d$) para cargas residenciales se calculó mediante la ecuación:

$$D_d = N \times C_c \times F_d$$

Donde:
* **N:** Número de viviendas conectadas al tramo.
* **Cc:** Carga conectada unitaria asignada por vivienda (kW).
* **Fd:** Factor de demanda o coincidencia según la Tabla CEN 220-32.

La Potencia Aparente ($S$) requerida para determinar la capacidad de transformación considera un factor de potencia $\cos\phi = 0,90$:

$$S = \frac{D_d}{\cos\phi}$$

La cargabilidad del transformador ($\%C$) se evaluó mediante:

$$\%C = \left( \frac{S_{\text{demanda}}}{S_{\text{nominal}}} \right) \times 100$$

### 4.2. Resumen del Balance de Cargas
* **Sector I (Calle 9B):** 36 viviendas + AP $\rightarrow S = 80,57\text{ kVA}$. Estado: *Sobrecargado (161,14%)*.
* **Sector II (Calle 9A):** 6 viviendas + AP $\rightarrow S = 12,62\text{ kVA}$. Transformador existente: 25 kVA Monofásico ($\%C = 49,52\%$). Estado: *Adecuado*.
* **Sector III (Calles 7 y 8):** 56 viviendas + Minimarket Alenca. Estado: *Requiere separación de circuitos comerciales*.

---

## 5. ESPECIFICACIONES TÉCNICAS Y PROPUESTA DE REINGENIERÍA

### 5.1. Reestructuración de la Transformación
* **Subdivisión del Sector I:** Se proyecta la fragmentación del circuito secundario mediante la incorporación de un nuevo punto de transformación, dividiendo la carga de las 36 viviendas en dos subsectores de 18 casas cada uno, alimentados con unidades de $37,5\text{ kVA}$ o $50\text{ kVA}$, reduciendo la cargabilidad por debajo del 80% nominal.
* **Transformación Dedicada Comercial:** Instalación de una unidad de transformación independiente para el Minimarket Alenca, aislando la perturbación de motores de refrigeración de las líneas secundarias residenciales.

### 5.2. Conductores y Redes Aéreas
* **Red de Media Tensión (13,8 kV):** Conductor de aluminio con alma de acero tipo **ACSR / Arvidal 1/0 AWG** desnudo.
* **Red de Baja Tensión (120/240 V):** Líneas secundarias en conductor de aluminio **AAC 3/0 AWG** para los conductores de fase y **1/0 AWG** para el neutro de la red monofásica tres hilos.
* **Acometidas Residenciales:** Conductor concéntrico antifraude calibre 6 AWG o 8 AWG según consumo individual, conectado a la red primaria mediante conectores de compresión/cuña para eliminar puntos calientes.

### 5.3. Sistema de Protecciones y Alumbrado Público
* **Media Tensión:** Cada banco o unidad de transformación dispondrá de cortacircuitos de expulsión (C/C) de $15\text{ kV} / 100\text{ A}$ con eslabón fusible ajustado a la potencia del transformador.
* **Protección contra Sobretensiones:** Pararrayos de distribución de óxido de zinc tipo polimérico para $12\text{ kV}$ conectados en la derivación de la red primaria.
* **Alumbrado Público:** Sustitución del parque de luminarias deterioradas por luminarias con tecnología LED de alta eficiencia con fotocelda individual, en cumplimiento con la norma **COVENIN 3650-00**.

---

## 6. SIMULACIÓN Y VALIDACIÓN EN ETAP

Se construyó el diagrama unifilar del sistema en el software de ingeniería **ETAP**, modelando las impedancias de los conductores Arvidal y AAC, los transformadores y los bloques de carga estática e inductiva.

El análisis de flujo de carga (*Load Flow Analysis*) confirmó que:
1. Las tensiones en las barras secundarias de los transformadores se mantienen dentro del rango de regulación del $\pm 5\%$ ($114\text{ V}$ – $126\text{ V}$ para la tensión base de $120\text{ V}$).
2. Se eliminan las sobrecargas térmicas en todos los equipos de transformación de la urbanización, garantizando un margen de reserva para crecimiento de demanda no menor al 20%.

---

## 7. MARCO NORMATIVO APLICADO

El desarrollo técnico del proyecto se ajustó a los requerimientos de las siguientes normas venezolanas:
* **COVENIN 200:** Código Eléctrico Nacional (CEN).
* **COVENIN 159:** Transformadores de distribución. Definiciones, requisitos y ensayos.
* **COVENIN 3650-00:** Alumbrado público. Criterios de diseño y eficiencia energética.
* **Normas y Criterios de Construcción de Redes de Distribución de CADAFE / CORPOELEC**.
