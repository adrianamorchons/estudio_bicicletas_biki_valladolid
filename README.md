# 🚲 Análisis integral y optimización logística de la red BIKI Valladolid

Proyecto integral de **Operations & Supply Chain Analytics, Machine Learning y Modelado Financiero** desarrollado en **Python 3.12**. Tomando como caso de estudio el sistema de movilidad compartida **BIKI de Valladolid** (gestionado por AUVASA), el análisis aborda problemas críticos de cualquier operación tecnológica o logística de última milla: **ingesta de datos en tiempo real vía API**, **optimización de inventario y puntos de reposición**, **predicción de demanda/capacidad** y **evaluación de retorno de inversión (CAPEX/OPEX/Payback)**.

---

## 💡 Resumen Ejecutivo e Impacto de Negocio (*Key Insights*)

* **Alerta de Saturación de Capacidad (Septiembre 2026):** El modelo predictivo de regresión lineal ($Y = 212,89X + 6.286,53$) proyecta un crecimiento de **+213 usuarios nuevos/mes**, alcanzando el umbral crítico de estrés operativo (**15.696 usuarios**, ratio 9:1 sobre 1.744 anclajes) en el **mes 44,2**, lo que hace indispensable la expansión de infraestructura.
* **Optimización de Stock de Seguridad (Montecarlo):** La simulación de **10.000 escenarios** en nodos críticos (como Plaza Circular) determina un **4,5 %** de riesgo de rotura de stock en hora punta, fijando un **stock de seguridad de 9 unidades** y un **punto de reposición óptimo de 27 unidades** (95 % de confianza).
* **Viabilidad Financiera de Expansión (Payback < 18 meses):** La ampliación metropolitana hacia Arroyo de la Encomienda y Zaratán requiere un **CAPEX de 425.400 €** y un **OPEX de 53.880 €/año**, alcanzando el *break-even* en el **mes 6 del Año 2** y generando un **beneficio neto acumulado de 2.241.861,62 € al cierre del Año 5**.

---

## 📊 Arquitectura Analítica (5 Bloques Metodológicos)

### 1. Ingesta en Tiempo Real y Diagnóstico Operativo
* **Monitorización vía API (Protocolo GBFS):** Conexión directa con los *endpoints* oficiales (`station_information` y `station_status`) de AUVASA para auditar en vivo las **104 estaciones activas** (con mecanismo automático de respaldo *offline*).
* **Detección de Cuellos de Botella (Saturación vs. Rotura de Stock):**
  * *Nodos saturados:* Facultad de Medicina (**95,65 %**), Polideportivo Ponce de León (**91,30 %**) y Barrio Arcas Reales (**90,91 %**).
  * *Nodos con déficit de inventario:* Plaza de Santa Cruz (**13,33 %**) y Calle de Andalucía (**15,38 %**).
* **Elasticidad Estacional y Preferencia de Producto:** Análisis del histórico 2025 que confirma una cuota del **82,8 %** para el producto eléctrico (alcanzando el **86,84 %** en agosto por fatiga térmica y topografía), frente al repunte del producto mecánico en septiembre-octubre (**20,81 %** y **20,14 %**) por estacionalidad académica.

---

### 2. Predicción de Demanda y Capacidad (Regresión Lineal)
* Entrenamiento de modelo sobre la serie histórica de altas mensuales para anticipar el punto de saturación estructural de la red y dimensionar la oferta antes de degradar la experiencia de usuario (*Customer Experience*).

---

### 3. Machine Learning, Ciencia de Redes y Simulación de Inventario
* **Segmentación Operativa (`K-Means`):** Clasificación no supervisada de las estaciones en **4 clústeres de comportamiento** (*Nodos Críticos Saturados*, *Centrales Equilibrados*, *Estándar/Periféricos* y *Macro-nodos Atípicos*).
* **Análisis de Centralidad (`NetworkX`):** Identificación de nodos puente críticos en la topología de la red (**Calle Arca Real**, **Plaza Circular** y **Calle Joaquín Velasco Martín**).
* **Simulación de Montecarlo (10.000 iteraciones):** Cálculo probabilístico de *stock* de seguridad y dimensionamiento óptimo de infraestructura (recomendando **35 anclajes** frente a 30 en la futura estación de *Zaratán – Plaza de la Ronda* para cubrir el percentil 95 de demanda de **34 unidades**).

---

### 4. Modelado de Elección del Consumidor (Logit) y Enrutamiento (OSRM)
* **Modelo de Elección Discreta + Montecarlo:** Simulación de **10.000 trayectos por corredor** cruzando sensibilidad al precio, distancia, pendiente e incomodidad térmica (desviación respecto a 18 ºC):
  * *Centro – Campus Miguel Delibes (UVa):* **59,5 % eléctrica** / **40,5 % mecánica** (alta sensibilidad al precio en segmento universitario).
  * *Plaza Circular – HURH / UEMC:* **97,2 % eléctrica**.
  * *Zaratán / Arroyo – Valladolid Centro:* **98,2 % eléctrica**.
  * *Parquesol – Facultad de Medicina (Ruta real OSRM de 5,60 km):* **98,97 % eléctrica**.

---

### 5. Estudio Demográfico y Plan Financiero (CAPEX, OPEX y Payback)
* **Análisis de Mercado Potencial:** Evaluación censal de los municipios de expansión, destacando el perfil demográfico joven de **Arroyo de la Encomienda** (23.304 hab., edad media 37,8 años) y **Zaratán** (6.386 hab., edad media 38,8 años).
* **Modelado de Rentabilidad a 5 Años:** Simulación de flujos de caja, punto de equilibrio (*month 18*) y beneficio neto acumulado (**2,24 M€**).

---

## 🛠️ Stack Tecnológico

* **Ingeniería y Procesamiento de Datos:** `Python 3.12`, `pandas`, `numpy`, `requests` (APIs REST/GBFS), `openpyxl`.
* **Machine Learning, Estadística y Grafos:** `scikit-learn` (`StandardScaler`, `KMeans`, `LinearRegression`), `networkx`, Simulación de Montecarlo.
* **Geolocalización y Enrutamiento:** `folium` (**Leaflet.js**) y API de **OSRM** (*Open Source Routing Machine*).
* **Visualización Ejecutiva:** `plotly`, `matplotlib` y `seaborn`.

---

## 🚀 Cómo Ejecutar el Proyecto

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com
   cd estudio_bicicletas_biki_valladolid
   ```

2. **Instala las dependencias:**
   ```bash
   pip install pandas numpy notebook matplotlib seaborn plotly scikit-learn networkx folium requests openpyxl
   ```

3. **Ejecuta el Notebook:**
   ```bash
   jupyter notebook analisis_servicio_biki_valladolid.ipynb
   ```

---

## 🗺️ Mapa Interactivo: Simulación de Ruta Real (OSRM + Folium)

<img width="1594" height="932" alt="Simulación de ruta real BIKI Valladolid" src="https://github.com/user-attachments/assets/c11b5e59-6b81-42df-b87f-37654aceb956" />

Figura X: Enrutamiento real calculado mediante OSRM + Folium para el corredor Parquesol – Facultad de Medicina (5,60 km), donde la bicicleta eléctrica alcanza una probabilidad de elección del 98,97 %. 
