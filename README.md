# ⚡ Rediseño y Reingeniería de la Red de Distribución Eléctrica: Urbanización "La Arboleda I"

![Estado del Proyecto](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)
![Nivel de Tensión MT](https://img.shields.io/badge/Media%20Tensi%C3%B3n-13.8_kV-blue?style=for-the-badge)
![Nivel de Tensión BT](https://img.shields.io/badge/Baja%20Tensi%C3%B3n-120%2F240_V-blue?style=for-the-badge)
![Ubicación](https://img.shields.io/badge/Ubicaci%C3%B3n-Trujillo%2C%20Venezuela-yellow?style=for-the-badge)
![Software](https://img.shields.io/badge/Simulaci%C3%B3n-ETAP%20%2F%20AutoCAD-red?style=for-the-badge)

## 📌 Descripción del Proyecto

Este repositorio contiene la investigación, diagnóstico y propuesta integral de reingeniería para la red de distribución eléctrica en Media (MT) y Baja Tensión (BT) de la **Urbanización "La Arboleda I"**, ubicada en el Municipio San Rafael de Carvajal, Estado Trujillo, Venezuela[cite: 3].

El proyecto aborda la problemática de calidad de servicio y caídas de tensión de 250 viviendas distribuidas en 7 sectores y comercios locales (destacando el Minimarket Alenca)[cite: 3], alimentados a través de un circuito a **13,8 kV** de más de 10 km proveniente de la Subestación Valera I[cite: 3].

---

## 🔍 Diagnóstico Situacional

Durante el levantamiento de campo y el estudio de carga, se identificaron las siguientes anomalías operativas:

* **Sobrecarga Severa en Transformadores:** El Sector I presenta un transformador de 50 kVA sometido a una demanda proyectada de $80,57\text{ kVA}$ (**161,14% de cargabilidad**)[cite: 3].
* **Caídas de Tensión Críticas:** Un $72\%$ de los usuarios perciben atenuación en iluminación y problemas de arranque en cargas inductivas durante la hora pico (06:00 p.m. – 11:00 p.m.)[cite: 3].
* **Interferencia Comercial:** Mezcla de cargas industriales de refrigeración (Minimarket Alenca) con el perfil de carga residencial[cite: 3].
* **Deterioro de Infraestructura:** Postes metálicos con corrosión en la base, retenidas dañadas y falta de mantenimiento en pica/poda[cite: 3].

---

## 📐 Metodología y Criterios de Cálculo

El análisis y la evaluación de cargas se basaron en la normativa venezolana vigente (**Código Eléctrico Nacional COVENIN 200**, COVENIN 159 y directrices CADAFE / CORPOELEC)[cite: 3].

### Formulación Empleada

1. **Demanda Diversificada Residencial ($D_d$):**
   $$D_d = N \times C_c \times F_d$$[cite: 3]
   *Donde $N$ es el número de viviendas, $C_c$ la carga conectada unitaria y $F_d$ el factor de demanda (CEN 220-32)[cite: 3].*

2. **Potencia Aparente Requerida ($S$):**
   $$S = \frac{D_d}{\cos\phi} \quad (\text{asumiendo } \cos\phi = 0,90)$$[cite: 3]

3. **Cargabilidad del Transformador ($\%C$):**
   $$\%C = \left( \frac{S_{\text{demanda}}}{S_{\text{nominal}}} \right) \times 100$$[cite: 3]

---

## 📊 Balance de Cargas y Evaluación por Sectores

| Sector / Ubicación | Configuración Existente | Usuarios / Cargas | Carga Calculada ($S$) | Cargabilidad ($\%$) | Condición Operativa |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sector I** (Calle 9B) | 1 $\times$ 50 kVA Monofásico[cite: 3] | 36 Viv. + AP[cite: 3] | $80,57\text{ kVA}$[cite: 3] | **161,14%**[cite: 3] | 🚨 **Sobrecarga Crítica**[cite: 3] |
| **Sector II** (Calle 9A) | 1 $\times$ 25 kVA Monofásico[cite: 3] | 6 Viv. + AP[cite: 3] | $12,62\text{ kVA}$[cite: 3] | **49,52%**[cite: 3] | Adecuada[cite: 3] |
| **Sector III** (Calles 7 y 8) | Banco Trifásico $3 \times 75\text{ kVA}$[cite: 3] | 56 Viv. + Comercio[cite: 3] | Mixta[cite: 3] | Elevada[cite: 3] | ⚠️ Desbalance / Interferencia[cite: 3] |

---

## 💡 Propuesta de Reingeniería

1. **Reestructuración y Subdivisión de Circuitos:**
   * División del Sector I mediante la adición de un nuevo punto de transformación, recortando la longitud de las colas de BT y manteniendo la cargabilidad en límites operativos ($<80\%$)[cite: 3].
   * Independización de la carga comercial del Minimarket Alenca mediante un punto de transformación dedicado[cite: 3].
2. **Dimensionamiento de Conductores:**
   * **Media Tensión (13,8 kV):** Conductor de aluminio Arvidal / ACSR 1/0 AWG[cite: 3].
   * **Baja Tensión (120/240 V):** Conductor AAC 3/0 AWG para fases y 1/0 AWG para neutro[cite: 3].
3. **Equipos de Protección y Seccionamiento:**
   * Coordinación con cortacircuitos de expulsión $15\text{ kV} / 100\text{ A}$ y pararrayos de distribución de $12\text{ kV}$ para la protección de los devanados primarios[cite: 3].
4. **Alumbrado Público:**
   * Reemplazo a luminarias de tecnología LED de alta eficiencia con fotocelda individual (COVENIN 3650-00)[cite: 3].

---

## 🖥️ Simulación y Modelado en ETAP

El proyecto valida las caídas de tensión y los perfiles de carga mediante la simulación en **ETAP** (*Load Flow Analysis*), verificando que los voltajes en las acometidas más desfavorables se mantengan dentro del rango normativo de $120\text{ V} \pm 5\%$[cite: 3].

---

## 📋 Normativa Venezolana Aplicada

* **Fondo-COVENIN 200:** Código Eléctrico Nacional (CEN)[cite: 3].
* **COVENIN 159:** Transformadores de distribución[cite: 3].
* **COVENIN 3650-00:** Alumbrado público[cite: 3].
* **Criterios de Diseño y Normas de Construcción CADAFE / CORPOELEC**[cite: 3].

---
*Proyecto universitario de ingeniería eléctrica enfocado en sistemas de distribución de energía.*
