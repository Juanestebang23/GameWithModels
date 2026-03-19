# GameSim - Simulación de Computadores

Este proyecto es una simulación interactiva desarrollada en Python utilizando la biblioteca Pygame. Fue creado para el curso de **Simulación de Computadores** y destaca por la integración de modelos estocásticos para controlar la lógica del juego y el comportamiento de las entidades.

## 🚀 Características Principales

- **Modelos de Simulación:**
  - **Cadenas de Markov:** Utilizadas para determinar las transiciones de estado y acciones de los jefes (villanos).
  - **Simulaciones de Monte Carlo:** Aplicadas para la generación aleatoria de ítems, cambios de carril de enemigos y toma de decisiones basadas en probabilidades configurables.
- **Dinamismo Física:** Implementación de dinámicas de movimiento y colisiones.
- **Cinemáticas:** Integración de videos interactivos mediante VLC para mejorar la narrativa entre niveles.
- **Progresión:** 5 niveles con dificultad escalable y configuraciones específicas de probabilidad.

## 🛠️ Requisitos Técnicos

Para ejecutar este proyecto, asegúrate de tener instalado:

1. **Python 3.x**
2. **VLC Media Player** (indispensable para las cinemáticas).
3. **Dependencias de Python:**
   ```bash
   pip install pygame python-vlc keyboard
   ```

## 📂 Estructura del Proyecto

- `main.py`: Punto de entrada de la aplicación.
- `sim/`: Contiene los algoritmos de simulación (`markov.py`, `montecarlo.py`).
- `entities/`: Definición de los objetos del juego (jugador, enemigos, villanos, ítems, niveles).
- `constants/`: Valores constantes y configuraciones globales.
- `resources/`: Assets, fuentes, cinemáticas y archivos de configuración JSON.
- `utilities/`: Funciones auxiliares y generadores de números aleatorios.

## 🎮 Cómo Ejecutar

Desde la raíz del proyecto, ejecuta:

```bash
python main.py
```

Utiliza la **barra espaciadora** para omitir las cinemáticas y las flechas del teclado/controles definidos para jugar.

---

Desarrollado como proyecto práctico de Simulación de Computadores.
