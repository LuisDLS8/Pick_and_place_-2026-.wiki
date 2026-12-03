# Introducción
El presente proyecto consiste en el desarrollo de un sistema automatizado de Pick and Place, utilizando herramientas de visión artificial, comunicación entre dispositivos y control robótico, con el propósito de identificar, recoger y colocar diferentes figuras geométricas dentro de sus respectivos espacios en una base.

Para la solución del reto se utiliza una cámara web encargada de capturar imágenes del área de trabajo, una Raspberry Pi 5 para realizar el procesamiento de imágenes mediante MATLAB, la plataforma ThingSpeak para establecer la comunicación entre dispositivos y un brazo robótico UFACTORY Lite 6 encargado de realizar los movimientos necesarios para acomodar las figuras.

La integración de estos elementos permite desarrollar un sistema autónomo capaz de obtener información de su entorno y utilizarla para realizar acciones físicas, sin necesidad de proporcionar manualmente las coordenadas de cada objeto.

# Descripción del reto
El reto consiste en desarrollar un sistema capaz de identificar siete figuras geométricas distribuidas dentro de un área de trabajo, determinar su posición y orientación, reconocer sus respectivos espacios dentro de una base y realizar su colocación mediante un brazo robótico.

Las figuras utilizadas para el desarrollo del proyecto son:
* Círculo.
* Triángulo.
* Cuadrado.
* Pentágono.
* Hexágono.
* Estrella de cuatro picos.
* Estrella de seis picos.

El sistema debe ser capaz de reconocer las figuras tanto de manera individual como en conjunto, considerando diferentes posiciones y orientaciones dentro de la región de trabajo, además de realizar ciclos consecutivos hasta que no se detecten más parejas válidas de piezas y huecos disponibles.

# Solución
Para resolver el reto, el desarrollo del proyecto se dividió en diferentes etapas, permitiendo trabajar individualmente cada una de las funcionalidades necesarias antes de realizar su integración.