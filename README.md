# mueve-a-mario
juego interactivo de Mario que funciona con aurduino 
Perfecto 🚀 Te armo un **PRD (Product Requirements Document)** claro, breve y con un máximo de **5 secciones**, usando solo el **Arduino + acelerómetro/giroscopio (MPU-6050 o integrado en Explore IoT)** que ya definiste.



# 📄 Product Requirements Document (PRD)

![boceto](boceto.jpg)

**Proyecto:** Control tipo Wiimote casero para Mario con Arduino
**Responsable:** Juan Andrés Paniza Muñoz



## 1. Objetivo del producto

Diseñar y desarrollar un **control físico basado en movimiento**, utilizando un Arduino con acelerómetro/giroscopio para controlar a Mario en un emulador de PC. El sistema debe interpretar inclinaciones y sacudidas como acciones en el juego, sustituyendo un control tradicional por un **mando de gestos**.



## 2. Alcance

* **Entrada:** Lectura de datos en tiempo real desde el acelerómetro/giroscopio (MPU-6050 o integrado en Arduino Explore IoT).
* **Procesamiento:** Interpretación de movimientos físicos predefinidos (inclinación, sacudida, giro).
* **Salida:** Envío de comandos al emulador de Mario en PC mediante Python y librerías (pyautogui, pyserial).
* **Plataformas soportadas:** Emuladores de Mario en Windows, Linux o macOS.
* **No incluido:** Integración con sensores adicionales, conectividad inalámbrica (solo USB en la versión inicial).



## 3. Requerimientos funcionales

1. El sistema debe detectar:

   * Inclinación derecha → mover a Mario a la derecha.
   * Inclinación izquierda → mover a Mario a la izquierda.
   * Sacudir hacia arriba → Mario salta.
   * Girar rápidamente → Mario corre.

2. El Arduino debe enviar comandos vía **Serial** en formato de texto (ej. `"LEFT"`, `"RIGHT"`, `"JUMP"`, `"RUN"`).

3. El script en Python debe:

   * Interpretar los mensajes recibidos por Serial.
   * Mapearlos a teclas configuradas en el emulador (ej. ←, →, Z, X).
   * Asegurar la liberación de teclas cuando no hay acción detectada.



## 4. Requerimientos no funcionales

* **Compatibilidad:** El software debe funcionar con cualquier Arduino con sensor MPU-6050 o Explore IoT.
* **Latencia:** La respuesta entre movimiento y acción debe ser menor a 150 ms.
* **Usabilidad:** El control debe poder configurarse fácilmente sin experiencia avanzada en programación.
* **Estabilidad:** El sistema debe filtrar movimientos pequeños para evitar falsos positivos (zonas muertas).



 5. Entregables

* **Código Arduino** para la captura y envío de movimientos.
* **Script en Python** para interpretar señales y emular teclas
* **Documentación** (guía de conexión, instalación y calibración)
* **Storyboard visual** explicando a los jugadores cómo usar el control




