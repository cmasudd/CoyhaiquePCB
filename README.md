# ESP32 + SIM7600 Sensor Board (Coyhaique)

## Descripción del Proyecto

Este repositorio contiene los archivos de diseño de hardware (esquemáticos y placa PCB) diseñados en Autodesk EAGLE para una tarjeta basada en el microcontrolador **ESP32** integrada con el módulo de comunicación **SIM7600**. 

El propósito de esta placa es facilitar la conexión y adquisición de datos de múltiples sensores.

## Características Principales

* **Microcontrolador:** ESP32 (Wi-Fi y Bluetooth integrados).
* **Comunicación Móvil:** Módulo SIM7600 (soporte para 4G/LTE, GPS, etc.).
* **Integración de Sensores:** Diseñado para agregar y leer diversos sensores a través de sus pines de expansión y borneras.
* **Diseño CAD:** Archivos de diseño creados en EAGLE (`.sch`, `.brd` y archivos de fabricación CAM `.job`).

## Contenido del Repositorio

* `Board_760032.sch` / `Board_7600.sch`: Esquemáticos del diseño del circuito.
* `Board_760032.brd` / `Board_7600.brd`: Diseño de la placa de circuito impreso (PCB).
* `*.job`: Archivos en formato CAM Job de EAGLE para la generación de archivos base de manufactura (Archivos Gerber, Taladros, etc).
* Otros respaldos y librerías generadas por la herramienta.

## Autor

**Alejandro Rebolledo**  
* Correo electrónico: [arebolledo@udd.cl](mailto:arebolledo@udd.cl)


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
