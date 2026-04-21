# 🧩 Juego de Navegación en un Laberinto con Q-Learning

Agente de inteligencia artificial entrenado con **Q-Learning** para navegar un laberinto generado aleatoriamente, encontrando el camino óptimo desde el punto de inicio hasta la meta evitando obstáculos.

---

## 🎯 Objetivo

Desarrollar un entorno de laberinto dinámico y aplicar Aprendizaje por Refuerzo para que un agente aprenda a resolver el laberinto por sí solo, optimizando su ruta a través de la experiencia acumulada en múltiples episodios de entrenamiento.

---

## 📁 Estructura del proyecto

```
├── Juego_de_Navegación_en_un_Laberinto.ipynb
└── README.md
```

---

## 🔄 Pipeline del proyecto

1. **Generación del laberinto** — Matriz NxN con obstáculos aleatorios, punto de inicio y meta configurables
2. **Definición del entorno** — Sistema de recompensas: +100 (meta), -100 (pared), -1 (paso libre)
3. **Política epsilon-greedy** — Balance entre exploración aleatoria y explotación del conocimiento acumulado
4. **Entrenamiento Q-Learning** — Actualización iterativa de la tabla Q durante 500 episodios
5. **Visualización** — Renderizado del laberinto y la ruta óptima aprendida por el agente

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **NumPy** — Representación matricial del laberinto y tabla Q
- **Matplotlib** — Visualización del laberinto y rutas aprendidas

---

## 🤖 Algoritmo: Q-Learning

| Parámetro | Valor | Descripción |
|---|---|---|
| `alpha` | 0.1 | Tasa de aprendizaje |
| `gamma` | 0.9 | Factor de descuento |
| `epsilon` | 0.1 | Probabilidad de exploración |
| `episodios` | 500 | Iteraciones de entrenamiento |

**Acciones disponibles**: arriba, abajo, izquierda, derecha

**Representación del laberinto**:
- `0` — Camino libre
- `1` — Obstáculo
- `9` — Meta

---

## 💡 Por qué Q-Learning

Q-Learning es el algoritmo más adecuado para este tipo de problema por su facilidad de implementación, estabilidad en entornos discretos y su manejo natural del balance entre exploración y explotación mediante la política epsilon-greedy.

---

## 🚀 Cómo ejecutar

1. Clonar el repositorio
2. Instalar dependencias:
```bash
pip install numpy matplotlib
```
3. Abrir el notebook:
```bash
jupyter notebook Juego_de_Navegación_en_un_Laberinto.ipynb
```

---

## 👤 Autor

Proyecto desarrollado como parte de la formación en Data Science y Machine Learning con Python.
