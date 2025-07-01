### **1. Usando la línea de comandos (CLI / Terminal)**

#### Grabar logs mientras ejecutas la app:

```bash
flutter logs > flutter_log.txt
```

* Esto grabará todo lo que salga por consola al archivo `flutter_log.txt`.

#### También puedes añadir la fecha al nombre del archivo:

```bash
flutter logs > "log_$(date +%Y-%m-%d_%H-%M-%S).txt"
```

#### Para ver los logs en tiempo real y guardarlos:

```bash
flutter logs | tee flutter_log.txt
```

---

### **2. Usando VS Code**

1. Abre tu proyecto Flutter en VS Code.
2. Asegúrate de tener un dispositivo/emulador conectado.
3. Ejecuta la app (`F5` o “Run > Start Debugging”).
4. En la barra lateral inferior, haz clic en **“Output”** y elige `Flutter` en el selector de canal.
5. Copia los logs y pégalos en un archivo de texto:

   * Clic derecho > **“Select All”**
   * Clic derecho > **“Copy”**
   * Pégalos en un archivo (`Ctrl+Shift+V` en un editor como VS Code o Gedit)

---

### **3. Usando Android Studio**

1. Abre el proyecto en Android Studio.
2. Ejecuta la app en un emulador o dispositivo.
3. Abre el panel **Logcat** (abajo, normalmente visible como pestaña).
4. Filtra por tu aplicación:

   * En el selector “Show only selected application”, elige tu app.
5. Para guardar los logs:

   * Clic derecho sobre el panel de log → **Save Log to File...**
   * Elige una ubicación y guárdalo como `logs.txt`

---

### Recomendaciones al enviar logs:

* Incluye **fecha y hora**.
* Especifica si fue una **instalación limpia o una actualización**.
* Menciona si estabas usando un **emulador o dispositivo físico**.
* Incluye la **versión de la app y el sistema operativo**.
* Si puedes, **describe brevemente qué estabas haciendo cuando ocurrió el error**.
