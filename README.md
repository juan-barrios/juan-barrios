# Hola, soy Juan Barrios 👋

**Estudiante de Ingeniería Biomédica en la Universidad de Monterrey (UDEM), en Monterrey, México.**
Me gusta construir tecnología completa: desde el circuito y el firmware que leen un sensor hasta el software que procesa los datos y la aplicación que los muestra. Uno la ingeniería biomédica con el desarrollo de software, y busco una práctica profesional en desarrollo de software, datos o tecnología para la salud.

<!-- TODO (Juan): si quieres, agrega aquí una línea sobre tu experiencia actual, por ejemplo tu práctica en un hospital. -->

---

## Lo que hago

- **Sistemas embebidos e instrumentación:** programo microcontroladores en C y C++ (PIC16F887, Arduino UNO, ESP32-CAM), con ADC, temporizadores, PWM, interrupciones y comunicación serial.
- **Visión por computadora y análisis de datos:** proceso video y mediciones en Python con OpenCV y NumPy, y convierto los resultados en gráficas y archivos que se pueden revisar.
- **Aplicaciones web:** desarrollo apps en React y TypeScript con bases de datos en tiempo real (Firebase y Supabase), autenticación y reglas de seguridad.
- **Calidad:** escribo pruebas (pytest, Vitest) y uso GitHub Actions para revisar cada cambio automáticamente.

---

## Investigación

- **"Single-Model Symptom Extraction from Electronic Health Records"**: artículo aceptado y próximo a publicarse por la Sociedad Mexicana de Ingeniería Biomédica (SOMIB).

---

## Proyectos destacados

### [Lobo, el juego](https://github.com/juan-barrios/Lobo-The-Game)

Juego multijugador en tiempo real del clásico «Hombres Lobo»: cada jugador usa su propio teléfono y la partida se sincroniza al instante entre todos. Tiene salas con invitación por QR, fases de noche y día, votaciones y reglas de seguridad que separan la información pública de la secreta.

<p align="center">
  <img src="assets/lobo-partida.png" alt="Cuatro pantallas de una partida en celular: revelación del rol de Hombre Lobo, acción nocturna de los lobos, votación de día y pantalla final" width="820">
</p>

*React, TypeScript, Firebase (Auth + Realtime Database), Vitest, GitHub Actions.*

### [Microprocesadores (PIC16F887)](https://github.com/juan-barrios/Microprocesadores)

15 prácticas y 2 proyectos de sistemas embebidos en C, desde encender un LED hasta un simulador de elevador de 6 pisos controlado por una máquina de estados con interrupciones de temporizador. Cada trabajo se simuló en Proteus y se armó en protoboard.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/c51abb94-2463-4321-a420-dad0d53d1283" alt="Simulador de elevador funcionando: el LCD muestra piso actual, piso objetivo y estado mientras los LEDs indican el piso" height="260"><br>
      <sub><b>Simulador de elevador:</b> teclado 4×4, LCD 16×2 y máquina de estados</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/69f6201c-55f5-4e3b-8850-a72897ec1db1" alt="Personaje en un LCD 16x2 que se mueve con un joystick, cruza los bordes y salta al presionar un botón" height="260"><br>
      <sub><b>Videojuego con joystick:</b> ADC de dos canales en un LCD 16×2</sub>
    </td>
  </tr>
</table>

*C (XC8), MPLAB X, Proteus, GitHub Actions.*

### Más proyectos

| Proyecto | Qué hace | Tecnologías |
|---|---|---|
| [**Caracterizador de β**](https://github.com/juan-barrios/Proyecto-Final-Laboratorio-de-Electr-nica) | Sistema embebido que mide automáticamente la ganancia β de un transistor de potencia y grafica β contra I<sub>C</sub>. Incluye un Arduino simulado para probar todo sin hardware. | Arduino UNO, C++, Python, pytest |

#### Próximamente públicos

<!-- TODO (Juan): cuando hagas público cada repositorio, cambia su nombre por el enlace y súbelo a la tabla de arriba:
     https://github.com/juan-barrios/Monitor-postura
     https://github.com/juan-barrios/Storage-Manager -->

- **Monitor de postura:** una ESP32-CAM transmite video a una app en Python que sigue tres marcadores de color (oreja, hombro y cadera), calcula el ángulo del hombro y avisa cuando la postura se sale del rango. Proyecto de Instrumentación Médica. *ESP32-CAM, Python, OpenCV, pytest.*
- **Storage Manager:** inventario del hogar con escáner de códigos de barras, categorías, alertas de existencias y estadísticas de consumo. *React, TypeScript, Supabase.*

---

## Tecnologías

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![Microchip PIC](https://img.shields.io/badge/PIC16F887-E31937?logo=microchip&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

---

## Contacto

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan%20Gerardo%20Barrios%20Garc%C3%ADa-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-gerardo-barrios-garc%C3%ADa/)

<!-- TODO (Juan): si quieres, agrega el correo que quieras mostrar a reclutadores. -->

Estoy abierto a prácticas profesionales y proyectos donde la ingeniería biomédica y el software se encuentren.
