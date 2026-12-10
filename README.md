# Motorsense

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

.El sistema trabaja mediante un ESP32 que recibe información de tres sensores instalados en el motor:

.Vibración (SW-420): detecta movimientos y vibraciones anormales que pueden indicar problemas mecánicos.

.Temperatura (LM35): mide el calentamiento de la carcasa del motor para identificar posibles condiciones de sobretemperatura.

.Corriente (ACS712): mide el consumo eléctrico y permite reconocer posibles condiciones de sobrecarga.

.El ESP32 procesa las mediciones cada 2 segundos y determina si el motor se encuentra en estado normal, de advertencia o crítico. También  envía los datos mediante Wi-Fi a un panel de monitoreo desarrollado en Python.

.En este panel se utilizan algoritmos de aprendizaje automático para clasificar las condiciones del motor y analizar la tendencia de las mediciones, permitiendo proyectar su comportamiento aproximadamente 20 segundos hacia el futuro. Si se detecta una condición anormal, el sistema activa alertas mediante LEDs, buzzer y una pantalla LCD.
