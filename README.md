# 💡 Control de LED WS2812 con ESP32 + MQTT + Página Web

Proyecto realizado por **Deyvi Zapata**  
Este sistema permite **controlar un LED WS2812** conectado a un **ESP32-S3** desde una **página web en tiempo real**, usando **HiveMQ Cloud (MQTT)** como puente de comunicación.

---

## 🌐 Descripción General

Este proyecto demuestra cómo integrar:
- 🧠 **ESP32-S3** para recibir mensajes MQTT y cambiar el color del LED WS2812.  
- ☁️ **HiveMQ Cloud** como broker MQTT seguro (TLS / puerto 8883).  
- 💻 **Página web moderna (HTML + JS)** que publica mensajes MQTT con color HEX.

Cuando cambias el color en la página, el ESP32 recibe un mensaje JSON como este:

```json
{
  "cmd": "color",
  "color": "#ff0000"
}
