# Interpreting My 15-in-1 Air Quality Detector Readings Around the Garden & Flock

**By José Flor – OzFlor**  
*1992/2026 — Nature shares freely, so do I. Use this kindly, credit OzFlor, and keep it out of business hands.*  
*Independent Naturalist Poultry Farmer, Breeder & Observer | GameSilkies Project (`gamesilkies.com`)*

---

## Overview

When monitoring microclimate, ambient smoke, and air quality around my garden and non-commercial home pet flock (Gamefowl, Silkies, and experimental GameSilkies crosses), I use a multi-sensor **Tuya WiFi 15-in-1 Air Quality Detector (`MT15/MT29`)**.

Because consumer multi-sensor air quality meters combine different optical and chemical sensing technologies in a compact housing, each number on the screen tells a different story. Below is a clear breakdown of what each parameter means, how I interpret the values from my field logs (such as my **15–16 December 2026** logs in Nong Rong, Nong Khae, Saraburi, Thailand), and what caveats to keep in mind when reading them outdoors or inside sleeping enclosures.

---

## 1. Particulate Matter (`PM0.3`, `PM1.0`, `PM2.5`, `PM10`)

Particulate matter measures microscopic solid particles and liquid droplets suspended in the air, expressed in micrograms per cubic meter ($\mu	ext{g/m}^3$). In a rural/semi-urban garden setting, these values are the primary indicators of **wood/charcoal smoke, haze, and airborne dust**.

* **`PM2.5` (Fine Particles $\le 2.5\ \mu	ext{m}$):**  
  * *What it reflects:* Fine combustion particles from distant charcoal production, biomass burning, and regional haze. Because these particles are microscopic, they can remain suspended and drift indoors even after strong smoke odors fade.
  * *Field interpretation:* In my 15–16 December 2026 logs, `PM2.5` consistently sat around **13–15 $\mu	ext{g/m}^3$** across indoor and outdoor locations—showing that even when active fan ventilation cleared noticeable smoke smell inside the bedroom and sleepers, a low-level baseline of fine particles remained in the air.
* **`PM10` (Coarse Particles $\le 10\ \mu	ext{m}$):**  
  * *What it reflects:* Larger dust, soil particles, pollen, and heavier ash.
  * *Field interpretation:* My readings typically track slightly above `PM2.5` at **18–21 $\mu	ext{g/m}^3$**.
* **`PM1.0` & `PM0.3` (Ultrafine Estimates):**  
  * *What it reflects:* Sub-micron smoke aerosols.
  * *Sensor quirk to note:* On compact optical laser counters like the `MT15/MT29`, `PM1.0` (e.g., **18–23 $\mu	ext{g/m}^3$**) sometimes displays a slightly higher number than `PM2.5` (**13–15 $\mu	ext{g/m}^3$**). This is a known estimation artifact in low-cost optical sensors, so I treat particulate figures as **relative trend indicators** rather than laboratory gravimetric weights.

---

## 2. Combustion & Respiration Gases (`CO` and `CO₂`)

* **`CO` — Carbon Monoxide (`ppm`):**  
  * *What it reflects:* Incomplete combustion at close range (such as smoldering fires, engines, or unvented burning).
  * *Field interpretation:* Across all my indoor, sleeper, concrete, and garden checks, `CO` remained at **0 ppm** (`000`), confirming that smoke drifting from a burning source ~972 m southwest was diluted enough in open air not to create measurable carbon monoxide accumulation at the property.
* **`CO₂` — Carbon Dioxide (`ppm`):**  
  * *What it reflects:* Respiration (humans and birds in enclosed spaces) as well as ambient biological and combustion activity.
  * *Field interpretation:* Fresh outdoor baseline air typically sits near **400–450 ppm** (such as **435–444 ppm** inside well-ventilated areas with open windows and DC fans running). When `CO₂` rises to **636–988 ppm** outdoors or on the concrete area during smoky or stagnant periods—or during rapid walk-throughs—it signals either local plume/organic activity or that the sensor is still stabilizing after moving between microclimates.

---

## 3. Volatile Organic Compounds & Formaldehyde (`TVOC` and `HCHO`)

* **`TVOC` — Total Volatile Organic Compounds (`mg/m³`):**  
  * *What it reflects:* A broad, non-specific reading of airborne organic vapors, plant emissions, smoke hydrocarbons, household materials, and plastics.
  * *Field interpretation:* Low readings (**0.007–0.033 mg/m³**) indicate clean, well-ventilated air. Higher readings (**0.058–0.220 mg/m³**) recorded in the garden or concrete area reflect outdoor smoke compounds, soil/vegetation vapors, or transient sensor responses.
* **`HCHO` — Formaldehyde (`mg/m³`):**  
  * *What it reflects:* Aldehydes produced by biomass/wood smoke, off-gassing materials, or cross-sensitivity on metal-oxide (MOX) gas sensors.
  * *Field interpretation:* In clean indoor airflow, `HCHO` stayed very low (**0.003–0.010 mg/m³**), whereas outdoor checks during smoke/haze events climbed to **0.021–0.088 mg/m³**.

---

## 4. Device `AQI`, Temperature (`°C`), and Relative Humidity (`%`)

* **Device `AQI` (Air Quality Index):**  
  * A composite summary score calculated by the unit's internal firmware (`017`–`030`, labeled **Excellent** on the app interface when particulates and gases are low). Always look at the individual `PM2.5`, `CO₂`, and `TVOC` numbers alongside `AQI`, as a single spiked gas reading can push the index up even when particulates are unchanged.
* **Temperature (`°C`) & Relative Humidity (`RH %`):**  
  * Crucial context for flock comfort and heat stress. High ambient heat (**33–37 °C**) combined with humidity (**50–78%**) increases respiratory demand (panting) in chickens, making clean airflow from multi-blade DC fans vital during hazy or smoky days. *(Note: Direct afternoon sun or internal device warmth can push the meter's temperature reading a few degrees above shaded air temperature.)*

---

## 5. Important Field Caveats & What This Device Does *Not* Measure

1. **Sensor Warm-Up & Walk-Through Drift:**  
   Multi-sensor units need **30–60 minutes** of continuous power in a stationary spot to stabilize—especially right after unboxing or when moving quickly from room to garden. Rapid walk-through logs should always be marked as transient snapshots rather than steady-state baselines.
2. **Chicken Droppings & Ammonia (`NH₃`):**  
   This 15-in-1 detector measures particulates, `CO`, `CO₂`, `TVOC`, and `HCHO`—it **does not** have dedicated electrochemical sensors for **ammonia ($	ext{NH}_3$)** or **hydrogen sulfide ($	ext{H}_2	ext{S}$)**. Therefore, `TVOC` or `CO₂` shifts cannot be used as direct proof of chicken stools; visual inspection of fresh droppings, moisture control, and good ventilation remain essential.
3. **Observer Attribution:**  
   All environmental logs and readings are recorded by me as an independent naturalist caretaker and observer to document daily conditions around my flock, kept strictly distinct from formal laboratory or veterinary diagnostics.

---

## Hashtags

#AirQuality #AirQualityMonitor #PM25 #PM10 #CO2 #TVOC #HCHO #SmokeMonitoring #Microclimate #EnvironmentalLogging #NaturalistObservation #BackyardPoultry #ChickenCare #GameSilkies #OzFlor #HomesteadData #CitizenScience #OutdoorAirQuality #Ventilation #DataLogging

[This content is on Odysee main archive](https://odysee.com/@Fazenda.Mondego:5/Air.Detector.Interpretations161226:5)
