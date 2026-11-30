InterfazPIPEA
=============

Control de versiones interfaz
# PIPEA — Interfaz de Configuración de Nodos Inalámbricos Para Expresiones Artísticas

Herramienta gráfica web (ejecutable localmente y fuera de línea) para configurar dinámicamente los nodos inalámbricos **ESP32** de la **Plataforma Inalámbrica para Expresiones Artísticas (PIPEA)** del laboratorio **Electrizarte** (Escuela de Ingeniería Eléctrica, Universidad de Costa Rica), sin necesidad de editar ni recompilar el firmware (`.ino`) de cada microcontrolador.

---

## Características principales

* **Dos modos de operación independientes:**
  * **Modo Normal:** Configuración técnica nodo por nodo (asignación de teclas o disparadores a eventos en nodos que proponen, y vinculación de eventos, reacciones y parámetros en nodos que reaccionan).
  * **Modo Dramaturgia:** Configuración escénica organizada de izquierda a derecha mediante **Personajes**, asignación **Nodo-Personaje** y una matriz dinámica de **Puesta en escena** por *Pies*.
* **Operación 100 % fuera de línea (*offline*):** Todos los activos visuales y reactivos (`static/tailwind.css` y `static/alpine.min.js`) están empaquetados localmente.
* **Tolerancia a desconexiones y retención MQTT (`retain=True`):** Los nodos registrados permanecen editables aunque pierdan conexión temporalmente; las configuraciones se respaldan en `estado_nodos.json` y se publican retenidas en `pipea/config/<nombre_nodo>`.
* **Simulador virtual incluido (`simulador_nodo.py`):** Permite probar el registro, la configuración y el disparo de eventos sin depender de hardware ESP32 conectado.

---

## Estructura de archivos

### Archivos indispensables (NO eliminar)
* `app.py`: Servidor backend (FastAPI + Paho-MQTT) e interfaz web completa.
* `static/alpine.min.js`: Framework reactivo Alpine.js local (requerido para operar sin internet).
* `static/tailwind.css`: Hoja de estilos compilada localmente.

### Archivos de desarrollo y simulación
* `simulador_nodo.py`: Simulador de nodos virtuales alineado con las librerías reales del repositorio PIPEA (*SofíEA*, *LucíEA*, *BotonEA* y *tecladopc*).
* `requirements.txt`: Dependencias de Python del proyecto.
* `input.css`, `package.json`, `package-lock.json`: Archivos fuente de Tailwind CSS (solo necesarios si se desea recompilar `static/tailwind.css`).

### Archivos autogenerados
* `estado_nodos.json`: Persistencia local dividida en bloques independientes (`modo_normal` y `modo_dramaturgia`). Se crea automáticamente al ejecutar la aplicación.

---

## Instalación y ejecución en modo desarrollo

1. **Instalar dependencias de Python (Python 3.10 o superior):**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configurar el broker MQTT:**
   En `app.py` (y en `simulador_nodo.py` si se usa simulación), verificar las constantes `MQTT_BROKER`, `MQTT_PORT`, `MQTT_USER` y `MQTT_PASSWORD` según se utilice el broker local Mosquitto de PIPEA (`192.168.1.50`) o un broker de pruebas.

3. **Iniciar la interfaz de configuración:**
   ```bash
   # En Windows
   py app.py

   # En Linux
   python3 app.py
   ```
   El navegador abrirá automáticamente `http://127.0.0.1:8000`.

4. **(Opcional) Iniciar el simulador de nodos en otra terminal:**
   ```bash
   # En Windows
   py simulador_nodo.py

   # En Linux
   python3 simulador_nodo.py
   ```

---

## Generación del ejecutable autocontenido (`PIPEA_Config`)

Antes de compilar, elimine las carpetas `build/`, `dist/` y el archivo `PIPEA_Config.spec` si existen de compilaciones previas.

### En Windows (separador `;`)
```bash
py -m PyInstaller --onefile --name PIPEA_Config --add-data "static;static" app.py
```
El ejecutable se generará en `dist/PIPEA_Config.exe`.

### En Linux (separador `:`)
```bash
python3 -m PyInstaller --onefile --name PIPEA_Config --add-data "static:static" app.py
chmod +x dist/PIPEA_Config
```
El binario se generará en `dist/PIPEA_Config`.

---

## Tópicos MQTT del sistema

| Tópico | Dirección | Descripción |
| :--- | :--- | :--- |
| `pipea/registro/<node_id>` | Nodo $\rightarrow$ Interfaz | Registro periódico (*heartbeat*) con rol, tipo y parámetros disponibles del nodo. |
| `pipea/config/<nombre_nodo>` | Interfaz $\rightarrow$ Nodo | Configuración retenida (`retain=True`) con `mapeos_actuales` y/o `acciones_actuales`. |
| `pipea/evento/<nombre_evento>` | Proponente $\rightarrow$ Reactivos | Publicación en escena del evento ocurrido (`{"evento": "<nombre>"}`). |

---

## Documentación técnica y notas de desarrollo
* Consulta el documento técnico **`acuerdo_de_diseno.pdf`** (y su fuente `.tex`) para ver el contrato JSON completo por tipo y rol de nodo, los requerimientos de integración en el firmware ESP32 (`protocoleao`) y el manual de usuario detallado.
* **Nota:** La validación del Modo Normal y Modo Dramaturgia se realizó mediante simulador virtual; quedan pendientes las pruebas de integración en campo con los microcontroladores físicos ESP32 y la futura modularización de `app.py` (separando backend y frontend en archivos independientes).

---

**Autor:** Mario González Delgado (B63021) — Escuela de Ingeniería Eléctrica, Universidad de Costa Rica (II-2026).
