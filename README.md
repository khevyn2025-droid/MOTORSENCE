# Motorsense

Integrantes
- Espinoza Quispe Anthony
- Albornoz Tamayo Gian Carlos
- Palomino Ccopa Khevyn Jahir
- Mendoza Sanchez Jose Fabian

**El proyecto consiste en desarrollar un sistema de monitoreo y mantenimiento predictivo para motores eléctricos monofásicos de corriente alterna (AC). Su finalidad es detectar posibles fallas antes de que estas provoquen una avería o detengan el funcionamiento del motor. Para ello, utiliza tres sensores que miden continuamente la vibración, la temperatura y la corriente eléctrica consumida por el motor. Los datos obtenidos son enviados a un ESP32, que se encarga de procesarlos y evaluar las condiciones de funcionamiento. Mediante umbrales de seguridad, identifica estados normales, de advertencia y críticos. 

[![CI](https://github.com/lohitashva2004-netizen/context-aware-predictive-maintenance/actions/workflows/ci.yml/badge.svg)](https://github.com/lohitashva2004-netizen/context-aware-predictive-maintenance/actions)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![ESP32](https://img.shields.io/badge/hardware-ESP32--WROOM--32-red)
![License](https://img.shields.io/badge/license-MIT-green)

Además, transmite las mediciones mediante Wi-Fi hacia una plataforma de monitoreo que utiliza inteligencia artificial y algoritmos de aprendizaje automático. De esta manera, el sistema permite supervisar el estado del motor, reconocer comportamientos anormales y anticipar posibles fallas.**

<p align="center">
<img src="context-aware-predictive-maintenance/docs/images/fig03_breadboard_prototype.jpg" width="48%" alt="Breadboard prototype showing T:35.0C I:0.0A Vib:0 Normal on the LCD">
<img src="context-aware-predictive-maintenance/docs/images/fig05_dashboard_normal.jpg" width="48%" alt="Python Dash dashboard during normal operation">
</p>

---

## Funcionamiento

- El sistema trabaja mediante un ESP32 que recibe información de tres sensores instalados en el motor.

- Vibración (SW-420): detecta movimientos y vibraciones anormales que pueden indicar problemas mecánicos.

- Temperatura (LM35): mide el calentamiento de la carcasa del motor para identificar posibles condiciones de sobretemperatura.

- Corriente (ACS712): mide el consumo eléctrico y permite reconocer posibles condiciones de sobrecarga.

- El ESP32 procesa las mediciones cada 2 segundos y determina si el motor se encuentra en estado normal, de advertencia o crítico. También  envía los datos mediante Wi-Fi a un panel de monitoreo desarrollado en Python.

- En este panel se utilizan algoritmos de aprendizaje automático para clasificar las condiciones del motor y analizar la tendencia de las mediciones, permitiendo proyectar su comportamiento aproximadamente 20 segundos hacia el futuro. Si se detecta una condición anormal, el sistema activa alertas mediante LEDs, buzzer y una pantalla LCD.

## Monitoreo de variables

CÓMO SE ADQUIEREN, PROCESAN Y ANALIZAN LAS SEÑALES DE LOS SENSORES PARA IDENTIFICAR CONDICIONES ANORMALES Y PREDECIR POSIBLES FALLAS. EN LA PRÁCTICA EXPERIMENTAL, LA ADQUISICIÓN DE DATOS SE DIVIDE EN CUATRO MAGNITUDES CRÍTICAS:

- VIBRACIÓN MECÁNICA (SENSOR SW420): REGISTRO DEL NÚMERO DE PULSOS DE VIBRACIÓN GENERADOS POR EL MOTOR EN VENTANAS DE 2 SEGUNDOS. PERMITE IDENTIFICAR ALTERACIONES MECÁNICAS Y POSIBLES PERTURBACIONES EN LOS RODAMIENTOS.
- TEMPERATURA DEL MOTOR (SENSOR LM35): MEDICIÓN DE LA TEMPERATURA DE LA CARCASA DEL MOTOR EN GRADOS CELSIUS (°C), MEDIANTE UNA SEÑAL ANALÓGICA CON UNA SENSIBILIDAD DE 10 mV/°C. PERMITE DETECTAR ELEVACIONES TÉRMICAS ANORMALES.
- CORRIENTE ELÉCTRICA (SENSOR ACS712): MEDICIÓN DE LA CORRIENTE CONSUMIDA POR EL MOTOR EN AMPERIOS (A), MEDIANTE UNA SEÑAL ANALÓGICA ADAPTADA AL RANGO DE ENTRADA DEL ESP32. PERMITE IDENTIFICAR SOBRECARGAS Y CAMBIOS EN EL CONSUMO ELÉCTRICO.
- PREDICCIÓN DEL ESTADO Y TENDENCIA DEL MOTOR: PROCESAMIENTO DE LAS LECTURAS MEDIANTE UN MODELO RANDOM FOREST DE 100 ÁRBOLES Y REGRESIÓN LINEAL POR MÍNIMOS CUADRADOS. SE PROYECTAN 10 PASOS FUTUROS (APROXIMADAMENTE 20 SEGUNDOS) PARA IDENTIFICAR CONDICIONES NORMALES, DE ADVERTENCIA O CRÍTICAS.

![Three-layer architecture](context-aware-predictive-maintenance/docs/images/fig01_system_architecture.jpg)

```

 SW420 ─┐                                                    ┌─ Gauges, trends, alerts
 LM35  ─┼─▶ ESP32 ──TLS MQTT (8883)──▶ HiveMQ ──WSS (8884)──▶ Dash app on Render
 ACS712─┘     │  local thresholds                            │  Random Forest + forecast
              └─▶ LCD · LED · buzzer (works offline)         └─ trend indicator
```
Flujo de operacion:
-	Medición: los sensores registran vibración, temperatura y corriente.
-	Adquisición: el ESP32 obtiene las señales y organiza las lecturas en ventanas de dos segundos.
-	Verificación local: las lecturas se comparan con límites configurados.
-	Clasificación local: se asigna un estado Normal, Warning o Critical.
-	Notificación local: LCD, LEDs y buzzer informan el estado.
-	Comunicación: el ESP32 transmite las mediciones por Wi-Fi.
-	Análisis remoto: el panel Python ejecuta el modelo de clasificación y analiza las tendencias.
-    Pronóstico: se ajusta una recta a las últimas diez lecturas, se extrapolan diez pasos y se   cxdevalúa el escenario proyectado.

## Materiales y componentes

| Componentes | Cantidad / especificación consignada | Propósito |
|---|---|---|
| ESP32 | 1 UNIDAD | Control y comunicación inalámbrica |
| SW420 | 1 SENSOR | Detección de vibración mediante pulsos |
| LM35 | 1 SENSIOR | Medición de temperatura |
| ACS712 | Versión 5A | Medición de corriente |
| LCD 16×2 con FC | 1 pantalla | Visualización local |
| LEDs | 1 verde, 1 amarillo, 1 rojo | Indicación de estados |
| Buzzer piezoeléctrico | 1 unidad | Alarma sonora |
| Resistencias | 10 kΩ, 20 kΩ, 220 Ω y 330 Ω | Acondicionamiento y limitación de corriente |
| Protoboard y jumpers | Varios | Montaje experimental |
| Motor AC | 220 V, 1 A (según presentación) | Equipo bajo observación |
| Cautin, pasta y estaño | Herramientas de montaje | Conexiones y soldadura |

## Puntos debiles

- Aislamiento eléctrico y seguridad en 220 V AC: 
Riesgo de choque eléctrico, sobretensiones y ruido electromagnético (EMI) por conmutación y cargas inductivas y 
sin buen aislamiento y protección, el ESP32 puede dañarse o registrar mediciones erráticas.
- Dependencia crítica de Wi-Fi: 
Cortes o zonas sin señal en planta/taller interrumpen el envío en tiempo real.
Falta aclarar si existe almacenamiento local temporal (buffer) ante desconexiones.
- Dependencia crítica de Wi-Fi: 
Cortes o zonas sin señal en planta/taller interrumpen el envío en tiempo real y la falta aclarar si existe almacenamiento local temporal (buffer) ante desconexiones.
- Alcance limitado con tres variables: 
Vibración, temperatura y corriente dan una base útil, pero fallas como desgaste de capacitor, interruptor centrífugo o caídas de tensión pueden solaparse o exigir mayor tasa de muestreo y análisis de frecuencia (FFT).
- Falta de detalle en el montaje físico y calibración: 
Un mal acople mecánico del sensor de vibración o medir temperatura ambiente en vez de carcasa/bobinado invalida tanto los umbrales como el entrenamiento.


