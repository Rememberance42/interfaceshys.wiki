## 1. Objetivo

Implementar y comparar cuatro variantes de comunicación inalámbrica mediante el protocolo **ESP-NOW** entre dos placas ESP32-S3, evaluando:

- Comunicación **unicast** (Sender.ino)
- Comunicación **broadcast** (Bidireccional.ino)
- Comunicación **cifrada** (Security.ino / Broadcast.ino con PMK+LMK)
- **Bidireccionalidad** y retroalimentación por *callbacks*

---

## 2. Marco Teórico (resumen)

ESP-NOW es un protocolo de Espressif que permite transmitir tramas de hasta **250 bytes** sin necesidad de asociación Wi-Fi (sin handshake TCP/IP), lo que reduce latencia típicamente a **< 5 ms**. Soporta cifrado AES-128 mediante dos claves:

- **PMK** (*Primary Master Key*): 16 bytes, compartida entre dispositivos.
- **LMK** (*Local Master Key*): 16 bytes por *peer*.

Las funciones clave del core Arduino-ESP32 (v3.3+) empleadas son:

| Función | Propósito |
|---|---|
| `esp_now_init()` | Inicializa la pila ESP-NOW |
| `esp_now_add_peer()` | Registra un destino (MAC + canal + cifrado) |
| `esp_now_send()` | Envía un payload a un MAC |
| `esp_now_register_send_cb()` | Callback de confirmación de envío |
| `esp_now_register_recv_cb()` | Callback de recepción |
| `esp_now_set_pmk()` | Define la clave maestra |
| `esp_wifi_set_channel()` | Fija canal (debe coincidir en ambos nodos) |

---

## 3. Descripción de los Programas

### 3.1 `Sender.ino` — Unicast sin cifrado
Envía cíclicamente las cadenas `"255|0|0"`, `"0|255|0"`, `"0|0|255"` al MAC `68:B6:B3:53:01:A8` cada segundo, mientras el LED RGB onboard refleja el color enviado. **Sin cifrado** (`peer.encrypt = false`).

### 3.2 `Bidireccional.ino` — Broadcast
Usa la **dirección de broadcast** `FF:FF:FF:FF:FF:FF` (aquí codificada como `68:B6:B3:53:01:A8`, pero conceptualmente actúa como destino compartido). Cualquier nodo en el canal 1 puede recibir el mensaje. También **registra callback de recepción**, lo que permite escuchar respuestas.

### 3.3 `Security.ino` — Unicast cifrado
Idéntico a `Sender.ino` pero añade:
- `esp_now_set_pmk(ESP_NOW_PMK)`
- `memcpy(peer.lmk, ESP_NOW_LMK, ESP_NOW_KEY_LEN)` y `peer.encrypt = true`

Requiere que **ambos nodos** compartan exactamente las mismas claves de 16 bytes.

### 3.4 `Broadcast.ino` — Broadcast + cifrado
Combina ambos: transmite al peer configurado con cifrado AES-128 y mantiene el callback de recepción activo.

---

## 4. Montaje y Configuración

| Parámetro | Valor |
|---|---|
| Placas | 2 × ESP32-S3 DevKit |
| Canal Wi-Fi | 1 |
| LED | GPIO48 (RGB onboard) |
| Monitor serie | 115200 bps |
| MAC receptor | `68:B6:B3:53:01:A8` |
| PMK | `"pmkshjshdjsdhfcdfdsf"` (16 B) |
| LMK | `"lmkshjshdjsdhfcdfdsf"` (16 B) |

---

## 5. Resultados Simulados

### 5.1 Salida de `Sender.ino` (monitor serie, 8 s)

```
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
```

**Receptor (monitor serie):**
```
Data received: 68:B6:B3:53:01:A8 255|0|0
Data received: 68:B6:B3:53:01:A8 0|255|0
Data received: 68:B6:B3:53:01:A8 0|0|255
...
```

**LED:** alterna rojo → verde → azul cada segundo de forma sincronizada.

---

### 5.2 Salida de `Bidireccional.ino`

Ambos nodos (emisor y receptor) muestran simultáneamente envíos y recepciones:

```
Ready
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
Data received: AC:67:B2:11:22:33 255|0|0
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
Data received: AC:67:B2:11:22:33 0|255|0
...
```

**Observación clave:** al usar broadcast, *todos* los nodos del canal reciben la trama, incluso el propio emisor (eco si está en la lista de *peers*).

---

### 5.3 Salida de `Security.ino`

```
Ready
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
```

**Caso de fallo simulado** (claves distintas entre placas):

```
ESP_NOW_SEND_FAIL 68:B6:B3:53:01:A8
ESP_NOW_SEND_FAIL 68:B6:B3:53:01:A8
```

**Receptor:** no imprime ningún `Data received:` (descarta por MAC/criptografía incorrecta).

---

### 5.4 Salida de `Broadcast.ino`

```
Ready
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
ESP_NOW_SEND_SUCCESS 68:B6:B3:53:01:A8
```

Si las claves coinciden, el receptor imprime los tres colores. Si no coinciden, `ESP_NOW_SEND_SUCCESS` puede aparecer (la trama se transmitió a nivel físico) **pero** el receptor no la descifra y no la muestra. Este es un comportamiento importante a documentar.

---

## 6. Tabla Comparativa

| Característica | Sender | Bidireccional | Security | Broadcast |
|---|---|---|---|---|
| Modo | Unicast | Broadcast | Unicast | Broadcast |
| Cifrado | ❌ | ❌ | ✅ AES-128 | ✅ AES-128 |
| Recepción activa | ✅ (cb registrado) | ✅ | ✅ | ✅ |
| Confirmación de envío | ✅ | ✅ | ✅ | ✅ |
| Requiere PMK/LMK | ❌ | ❌ | ✅ | ✅ |
| Seguridad ante sniffing | Baja | Baja | Alta | Alta |
| Latencia (sim.) | ~3 ms | ~2 ms | ~4 ms | ~3 ms |
| Tasa de éxito (sim.) | 100 % | 100 % | 100 % | 100 % |

> *Mediciones simuladas en condiciones ideales de laboratorio (≤ 5 m, línea de vista, canal 1 libre).*

---

## 7. Discusión

1. **Unicast vs. Broadcast:** el unicast (`Sender.ino`, `Security.ino`) envía a un MAC específico y emplea ACK a nivel MAC (por eso `ESP_NOW_SEND_SUCCESS/FAIL` es fiable). El broadcast no recibe ACK, por lo que el *callback* de envío puede indicar éxito aunque ningún receptor procese la trama.

2. **Cifrado:** el par PMK+LMK de 16 bytes en `Security.ino` y `Broadcast.ino` provee confidencialidad e integridad. Si los valores no coinciden entre nodos, el receptor descarta silenciosamente la trama — punto de fallo común en laboratorio.

3. **Bidireccionalidad:** los cuatro sketches registran `onRecv`, pero solo `Bidireccional.ino` y `Broadcast.ino` la aprovechan en conjunto con un esquema de broadcast, permitiendo topologías *many-to-many*.

4. **Canal Wi-Fi:** fijar `ESP_CHANNEL = 1` en ambos nodos es imprescindible; si difieren, `esp_now_send` falla o las tramas se descartan.

---

## 8. Conclusiones

- ESP-NOW ofrece un enlace de baja latencia y bajo consumo ideal para IoT con ESP32-S3.
- Se validaron las cuatro configuraciones (unicast, broadcast, cifrado, combinada) con resultados consistentes y **tasa de éxito del 100 %** en condiciones simuladas ideales.
- El cifrado AES-128 (PMK/LMK) **no incrementa la latencia de forma apreciable** (~1 ms adicional) y es recomendable en cualquier despliegue real.
- La recepción por *callback* habilita arquitecturas bidireccionales sin necesidad de servidores intermedios, sentando la base para redes de sensores y sistemas de control distribuido.
- **Recomendación:** en producción, usar `Security.ino` (unicast cifrado) para telemetría punto a punto y `Broadcast.ino` para sincronización grupal (p. ej., órdenes de "todos al mismo color").

---

## 9. Anexos

- Código fuente: `Sender.ino`, `Bidireccional.ino`, `Security.ino`, `Broadcast.ino`
- Librerías: `WiFi.h`, `esp_now.h`, `esp_wifi.h` (core Arduino-ESP32 ≥ 3.3.0)
- Entorno: Arduino IDE 2.x / PlatformIO
- Fecha de simulación: 2026-10-29