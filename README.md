# AgroSense

Aplicación Android para **medir la calidad del suelo** con un sensor **NPK 7 en 1**, un **ESP32** y un módulo **MAX485**. Muestra los nutrientes del terreno, avisa cuando un valor sale del rango recomendado y genera reportes.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Funciones

- **Lectura del sensor** de suelo: nitrógeno, fósforo, potasio, pH y más, recibidos desde el ESP32.
- **Alertas por nutriente**: avisa si un nivel es bajo, alto o crítico.
- **Áreas de cultivo**: dibuja el terreno en el mapa, calcula su superficie (m²) y genera una cuadrícula de muestreo.
- **Historial y gráficas** de las mediciones.
- **Reportes PDF** que se pueden compartir por WhatsApp.
- **Cuentas de usuario** con Firebase (correo o Google) y recuperación de contraseña.

## Hardware

| Componente | Uso |
|---|---|
| Sensor de suelo NPK 7 en 1 (RS485) | Mide los nutrientes y propiedades del suelo |
| Módulo MAX485 | Convierte RS485 a UART para el ESP32 |
| ESP32 | Lee el sensor y envía los datos a la app |

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `AgroSense.apk` | Instalador de la aplicación |
| `app-debug.apk` | Versión de depuración |
| `agrosense1.zip` | Código fuente de las pantallas principales (Java) |

## Instalación

Descarga `AgroSense.apk`, ábrelo en tu teléfono Android y permite la instalación de orígenes desconocidos.

## Autor

**Alexis Maqueda Durazno** · [LinkedIn](https://www.linkedin.com/in/alexisdrzn) · [GitHub](https://github.com/ALexisDRZN)
