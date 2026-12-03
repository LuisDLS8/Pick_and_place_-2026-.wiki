# Sistema Pick and Place mediante Visión Artificial

## Introducción

El presente proyecto consiste en el desarrollo de un sistema automatizado de **Pick and Place**, utilizando herramientas de visión artificial, comunicación entre dispositivos y control robótico, con el propósito de identificar, recoger y colocar diferentes figuras geométricas dentro de sus respectivos espacios en una base.

Para la solución del reto se utiliza una cámara web encargada de capturar imágenes del área de trabajo, una Raspberry Pi 5 para realizar el procesamiento de imágenes mediante MATLAB, la plataforma ThingSpeak para establecer la comunicación entre dispositivos y un brazo robótico UFACTORY Lite 6 encargado de realizar los movimientos necesarios para acomodar las figuras.

La integración de estos elementos permite desarrollar un sistema autónomo capaz de obtener información de su entorno y utilizarla para realizar acciones físicas, sin necesidad de proporcionar manualmente las coordenadas de cada objeto.

---

## Integrantes del equipo

| Matrícula | Nombre |
| :--- | :--- |
| A01773799 | Luis De Los Santos Cadena |
| A01735807 | Andre Suárez Hernández |
| A01739517 | Jose Eduardo Muñoz Herrera |

---

## Descripción del reto

El reto consiste en desarrollar un sistema capaz de identificar siete figuras geométricas distribuidas dentro de un área de trabajo, determinar su posición y orientación, reconocer sus respectivos espacios dentro de una base y realizar su colocación mediante un brazo robótico.

Las figuras utilizadas para el desarrollo del proyecto son:

- Círculo.
- Triángulo.
- Cuadrado.
- Pentágono.
- Hexágono.
- Estrella de cuatro picos.
- Estrella de seis picos.

El sistema debe ser capaz de reconocer las figuras tanto de manera individual como en conjunto, considerando diferentes posiciones y orientaciones dentro de la región de trabajo, además de realizar ciclos consecutivos hasta que no se detecten más parejas válidas de piezas y huecos disponibles.

---

## Objetivo general

Desarrollar e implementar un sistema automatizado de Pick and Place que integre técnicas de visión artificial, comunicación mediante Internet de las Cosas (IoT) y control robótico, permitiendo identificar y colocar figuras geométricas en sus respectivos espacios de manera autónoma.

### Objetivos específicos

- Desarrollar un algoritmo de visión artificial mediante MATLAB para detectar y clasificar figuras geométricas.
- Obtener las coordenadas y orientaciones de las piezas y sus respectivos huecos.
- Implementar un proceso de calibración que permita transformar las coordenadas de la imagen a coordenadas físicas del robot.
- Desplegar el algoritmo de visión artificial en una Raspberry Pi 5 para su ejecución autónoma.
- Establecer una comunicación bidireccional entre la Raspberry Pi y la computadora mediante ThingSpeak.
- Desarrollar un algoritmo de control del brazo robótico mediante Python y el SDK de UFACTORY.
- Integrar los diferentes módulos para realizar un proceso automatizado de Pick and Place.

---

## Metodología de solución

Para resolver el reto, el desarrollo del proyecto se dividió en diferentes etapas, permitiendo trabajar individualmente cada una de las funcionalidades necesarias antes de realizar su integración.

### 1. Visión artificial

Se desarrolla un algoritmo de procesamiento de imágenes mediante MATLAB, utilizando una cámara web para obtener información del área de trabajo.

A través de técnicas de segmentación por color, operaciones morfológicas, análisis de propiedades geométricas y análisis de armónicos mediante la Transformada Rápida de Fourier (FFT), se realiza la identificación y clasificación de las figuras geométricas.

Además, se obtienen los centroides y las orientaciones de las piezas y sus respectivos huecos, utilizando múltiples fotogramas para mejorar la confiabilidad de las detecciones.

### 2. Calibración del sistema

Se establece una correspondencia entre el sistema de coordenadas de la imagen y el sistema de coordenadas físicas del robot mediante una calibración de cuatro puntos.

A partir de estos puntos se obtiene una matriz de homografía, la cual permite transformar las posiciones expresadas en píxeles a coordenadas en milímetros, posibilitando que la información obtenida por el sistema de visión pueda utilizarse para el posicionamiento del robot.

### 3. Implementación en Raspberry Pi

Una vez desarrollado el algoritmo de visión artificial, se adapta para su compilación y despliegue desde MATLAB hacia una Raspberry Pi 5.

La Raspberry Pi se encarga de realizar la adquisición y el procesamiento de imágenes de manera autónoma, obteniendo las coordenadas, orientaciones y clases de las figuras, sin depender de la ejecución continua del algoritmo desde una computadora externa.

### 4. Comunicación mediante ThingSpeak

Se establece una comunicación bidireccional entre la Raspberry Pi y la computadora encargada del control del robot mediante dos canales de ThingSpeak.

- **pick_and_place_vision:** permite transmitir los resultados obtenidos por el sistema de visión, incluyendo las coordenadas y orientaciones de las piezas y sus respectivos huecos.
- **pick_and_place_control:** permite enviar solicitudes de captura desde la computadora hacia la Raspberry Pi.

De esta manera, se consigue sincronizar la adquisición de imágenes con los movimientos del robot, evitando utilizar información duplicada o desactualizada.

### 5. Control y movimiento del robot

Se desarrolla un algoritmo en Python utilizando el SDK del robot UFACTORY Lite 6, encargado de interpretar las coordenadas y orientaciones obtenidas por el sistema de visión.

El algoritmo establece una secuencia de movimientos que permite aproximarse a la pieza, recogerla mediante la pinza, corregir su orientación, trasladarla hacia su hueco correspondiente, liberarla y regresar a una posición inicial denominada HOME.

### 6. Integración y automatización

Finalmente, se integran los módulos desarrollados para realizar ciclos automáticos de Pick and Place.

La computadora solicita una captura a la Raspberry Pi, recibe y valida los resultados mediante ThingSpeak y ejecuta el código correspondiente al movimiento del robot.

Una vez finalizada la secuencia de movimiento y verificado el regreso a HOME, se solicita una nueva captura. Este proceso se repite hasta que el sistema deja de encontrar parejas válidas durante tres capturas consecutivas o se presenta alguna condición que requiere detener la ejecución.

La ausencia de parejas válidas no implica necesariamente que todas las piezas hayan sido colocadas, por lo que el resultado final también se comprueba físicamente.

---

## Herramientas y tecnologías utilizadas

### Hardware

| Componente | Función dentro del proyecto |
| :--- | :--- |
| UFACTORY Lite 6 | Ejecución de los movimientos de Pick and Place. |
| Raspberry Pi 5 | Adquisición y procesamiento autónomo de imágenes. |
| Cámara web | Captura de imágenes del área de trabajo. |
| Computadoras | Desarrollo, despliegue, comunicación y control del sistema. |
| Pinza robótica | Agarre y liberación de las figuras geométricas. |
| Figuras y base | Elementos físicos utilizados para realizar el reto. |

### Software

| Herramienta | Aplicación dentro del proyecto |
| :--- | :--- |
| MATLAB | Desarrollo de visión artificial, calibración, comunicación y coordinación del sistema. |
| Python | Desarrollo del algoritmo de movimiento del robot. |
| ThingSpeak | Comunicación bidireccional entre dispositivos. |
| UFACTORY Studio | Configuración y supervisión del robot. |
| xArm Python SDK | Comunicación y control del robot mediante Python. |
| Raspberry Pi OS | Sistema operativo para la ejecución de visión artificial. |
| GitHub | Control de versiones y documentación del proyecto. |
| SolidWorks | Diseño de componentes mecánicos utilizados en el proyecto. |

---

## Toolboxes y complementos de MATLAB

Para el desarrollo e implementación del sistema se utilizaron diferentes herramientas y complementos de MATLAB, los cuales permitieron realizar el procesamiento de imágenes, la generación de código y su despliegue hacia la Raspberry Pi.

| Toolbox o complemento | Aplicación dentro del proyecto |
| :--- | :--- |
| **Image Processing Toolbox** | Segmentación de imágenes, operaciones morfológicas, extracción de regiones, obtención de centroides y análisis de propiedades geométricas. |
| **MATLAB Coder** | Generación de código compilable a partir del algoritmo desarrollado en MATLAB. |
| **Embedded Coder** | Herramienta utilizada en el entorno de desarrollo para la generación de código destinado a sistemas embebidos. |
| **Raspberry Pi Blockset** | Comunicación, configuración y despliegue de programas hacia la Raspberry Pi. |

Adicionalmente, se utilizaron funciones propias de MATLAB para realizar operaciones matemáticas, análisis mediante FFT, transformaciones matriciales, comunicación HTTP y coordinación con programas externos.

### Principales funciones de MATLAB utilizadas

| Función | Aplicación |
| :--- | :--- |
| `rgb2hsv()` | Conversión de imágenes del espacio de color RGB a HSV. |
| `poly2mask()` | Generación de una máscara correspondiente a la región de interés. |
| `imopen()` | Eliminación de pequeñas regiones y ruido mediante apertura morfológica. |
| `imclose()` | Cierre de pequeñas discontinuidades dentro de las regiones detectadas. |
| `imfill()` | Rellenado de huecos dentro de regiones binarias. |
| `bwareaopen()` | Eliminación de regiones con un área inferior a la establecida. |
| `bwlabel()` | Identificación y etiquetado de componentes conectados. |
| `regionprops()` | Obtención de propiedades geométricas de las regiones detectadas. |
| `bwperim()` | Obtención del perímetro de las figuras. |
| `convhull()` | Cálculo de la envolvente convexa. |
| `accumarray()` | Agrupación de valores para la construcción de la firma radial. |
| `fft()` | Análisis de los armónicos de la firma radial para clasificar las figuras. |
| `atan2()` | Obtención de ángulos a partir de coordenadas cartesianas. |
| `coder.load()` | Incorporación de los parámetros de calibración durante la generación de código. |
| `coder.ceval()` | Llamada a funciones externas desde el código generado. |
| `deploy()` | Compilación y despliegue del programa hacia la Raspberry Pi. |

---

## Arquitectura general del sistema

El funcionamiento del proyecto se basa en la integración de tres módulos fundamentales:

1. **Visión artificial:** adquisición de imágenes, identificación de figuras y obtención de coordenadas y orientaciones.
2. **Comunicación:** intercambio de información entre la Raspberry Pi y la computadora mediante ThingSpeak.
3. **Control robótico:** interpretación de las coordenadas y ejecución de los movimientos necesarios para acomodar las figuras.

Estos módulos trabajan de manera conjunta, estableciendo un proceso de retroalimentación en el que cada movimiento del robot es seguido por una nueva adquisición de imágenes.

### Diagrama de arquitectura

```mermaid
flowchart LR
    A["Cámara web"] --> B["Raspberry Pi 5<br>Visión artificial en MATLAB"]
    B <-->|"Comunicación bidireccional"| C["ThingSpeak"]
    C <--> D["Computadora<br>MATLAB"]
    D --> E["Python<br>xArm SDK"]
    E <-->|"Ethernet"| F["UFACTORY Lite 6"]
```

---

## Diagrama de flujo general

El siguiente diagrama representa el funcionamiento general del sistema, desde la solicitud de captura hasta la ejecución del movimiento del robot y la repetición de los ciclos de Pick and Place.

```mermaid
flowchart TD
    A([Inicio]) --> B["Verificar robot en HOME"]
    B --> B1{"¿Robot preparado?"}
    B1 -->|No| Z([Detener proceso])
    B1 -->|Sí| C["Solicitar captura"]
    C --> D["ThingSpeak - Canal de control"]
    D --> E["Raspberry Pi - Captura de imágenes"]
    E --> F["Procesamiento de imágenes en MATLAB"]
    F --> G["Detección y clasificación de figuras"]
    G --> H["Obtención de coordenadas y orientaciones"]
    H --> I["Selección de pareja pieza-hueco"]
    I --> J["Publicación en ThingSpeak - Canal de visión"]
    J --> K["Recepción y validación en MATLAB"]
    K --> L{"¿Resultado válido?"}

    L -->|No| Z
    L -->|Sí| M{"¿Existe una pareja disponible?"}

    M -->|Sí| N["Reiniciar contador SIN_PAR"]
    N --> O["Ejecutar código de Python"]
    O --> P["Recoger pieza"]
    P --> Q["Corregir orientación"]
    Q --> R["Trasladar y colocar pieza"]
    R --> S["Regresar a HOME"]
    S --> T{"¿Secuencia correcta?"}
    T -->|Sí| B
    T -->|No| Z

    M -->|No| U["Incrementar contador SIN_PAR"]
    U --> V{"¿Tres capturas consecutivas sin pareja?"}
    V -->|No| B
    V -->|Sí| W([Finalizar proceso])
```

---

## Organización del repositorio

El repositorio se encuentra dividido en tres carpetas principales, con la finalidad de diferenciar las pruebas realizadas durante el desarrollo, los módulos funcionales independientes y el código final integrado.

| Carpeta | Descripción |
| :--- | :--- |
| `1. Visión Computacional` | Contiene las pruebas, experimentos y versiones anteriores desarrolladas durante el proyecto. |
| `2. Thingspeak` | Contiene los programas que permiten comprender y demostrar individualmente cada etapa del desarrollo. |
| `3. Movimiento robot` | Contiene los programas y dependencias necesarios para configurar, desplegar y ejecutar el sistema integrado. |

## Contenido de la Wiki

En los siguientes apartados se presenta la documentación correspondiente a cada una de las etapas desarrolladas durante el proyecto.

- Visión artificial.
- Calibración del sistema.
- Implementación en Raspberry Pi.
- Comunicación mediante ThingSpeak.
- Control y movimiento del robot.
- Integración del sistema final.
- Pruebas y resultados.

Cada apartado describe los fundamentos utilizados, el funcionamiento de los códigos y su participación dentro de la solución general del reto.