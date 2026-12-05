# IGNIS – Plataforma Web IoT de Detección de Incendios (ESP32)

Aplicación web interactiva para el monitoreo, documentación técnica y simulación de un prototipo IoT de detección de incendios basado en **ESP32**. Incluye integración con **Home Assistant / ESPHome**, mapa interactivo de conexiones y simulador de actuadores en tiempo real.

🔗 **Demo en vivo:** [Explorar IGNIS en GitHub Pages](https://idanidots.github.io/IGNIS/)

## ✨ Funcionalidades principales
* **Monitoreo y conexión IoT:** Interfaz preparada para conectarse con dispositivos físicos mediante cliente de Home Assistant (`ha-client.js`) y ESPHome.
* **Mapa interactivo de pines ESP32:** Visualización de conexiones GPIO, I2C y ADC para sensores (**BME280/BME680**, **MQ-2**, **flama**, **DHT11**) y actuadores (**servomotor**, **buzzer**).
* **Simulador de actuadores en vivo:** Laboratorio interactivo para probar la compuerta de ventilación controlada (PWM) y el generador de patrones sonoros.
* **Pruebas automatizadas:** Pruebas unitarias en `tests/` para el cliente de Home Assistant y la lógica de monitoreo.

## 🛠️ Tecnologías utilizadas
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla), Bootstrap
* **IoT / Integración:** ESP32, ESPHome, Home Assistant
* **Despliegue:** GitHub Pages

## 🚀 Ejecución local
1. Clona el repositorio:
   ```bash
   git clone [https://github.com/iDaniDots/IGNIS_PRO.git](https://github.com/iDaniDots/IGNIS_PRO.git)
   cd IGNIS_PRO
