# 🛰️ Simulador de Mecánica Orbital
> ⚠️ **Work in progress** — proyecto en desarrollo activo. La estructura y la matemática están definidas; el código se está implementando.

Simulación en tiempo real del movimiento de un satélite bajo la influencia gravitacional de un planeta. Implementado con integración numérica RK4, visualización animada en Pygame y gráficas de parámetros orbitales con Matplotlib.

---

## ¿Qué hace el programa?

El programa simula cómo se mueve un satélite en el espacio partiendo de una posición y velocidad inicial. En cada instante de tiempo:

1. Calcula la distancia entre el satélite y el planeta
2. Deduce la fuerza gravitacional en ese punto (Ley de Newton)
3. Actualiza la velocidad y posición del satélite
4. Dibuja el resultado en pantalla

Repetido miles de veces por segundo, esto produce la trayectoria orbital completa.

---

## Demo

```
[Tierra en el centro]
       *  ← satélite moviéndose
      . .
     .   .
    .     .   ← estela de la trayectoria
     .   .
      . .
```

La forma de la órbita depende enteramente de la velocidad inicial:
- Muy lenta → cae hacia el planeta
- Velocidad circular exacta → órbita circular perfecta
- Más rápida → órbita elíptica
- Demasiado rápida → escapa al infinito (velocidad de escape)

---

## Matemática utilizada

### Ley de Gravitación Universal

La aceleración que ejerce el planeta sobre el satélite:

```
a = -GM / r²
```

En componentes (x, y):

```
ax = -GM * x / r³
ay = -GM * y / r³

donde r = sqrt(x² + y²)
```

### Integración numérica — Runge-Kutta 4 (RK4)

El estado del satélite es `[x, y, vx, vy]`. Como la aceleración cambia en cada punto del espacio, no hay fórmula directa para calcular la posición futura. RK4 resuelve esto estimando la derivada en 4 puntos intermedios por cada paso de tiempo y promediándolos con pesos:

```
k1 = f(state)
k2 = f(state + dt/2 * k1)
k3 = f(state + dt/2 * k2)
k4 = f(state + dt   * k3)

state_siguiente = state + dt/6 * (k1 + 2k2 + 2k3 + k4)
```

Es el mismo método que usan simuladores de misiones reales de la NASA.

### Parámetros orbitales graficados

| Parámetro | Fórmula |
|---|---|
| Altitud | `r - R_planeta` |
| Velocidad | `sqrt(vx² + vy²)` |
| Velocidad circular | `sqrt(GM / r)` |
| Energía orbital | `v²/2 - GM/r` (negativa = órbita estable) |

---

## Estructura del proyecto

```
orbital-sim/
│
├── main.py          # Loop principal: inicializa pygame y corre la simulación
├── physics.py       # RK4, derivadas gravitacionales, constantes
├── orbit.py         # Estado del satélite, historial de posiciones
├── renderer.py      # Dibujado en pantalla: planeta, satélite, estela
└── plots.py         # Gráficas en tiempo real con Matplotlib
```

---

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tuusuario/orbital-sim
cd orbital-sim

# Instalar dependencias
pip install pygame matplotlib numpy
```

---

## Uso

```bash
python main.py
```

### Controles

| Tecla | Acción |
|---|---|
| `R` | Reiniciar simulación |
| `+` / `-` | Aumentar / reducir velocidad de simulación |
| `E` | Cambiar entre órbita terrestre y lunar |
| `ESC` | Salir |

---

## Condiciones iniciales por defecto

```python
# Órbita baja terrestre (similar a la ISS)
GM       = 3.986e14   # m³/s² — parámetro gravitacional de la Tierra
R_tierra = 6.371e6    # m
altitud  = 400_000    # m (400 km)

r0 = R_tierra + altitud
v0 = sqrt(GM / r0)    # velocidad circular exacta ≈ 7,669 m/s

estado_inicial = [r0, 0, 0, v0]  # [x, y, vx, vy]
```

Para obtener una órbita elíptica (como CAPSTONE), basta con modificar `v0`:

```python
v0 = sqrt(GM / r0) * 1.3   # 30% más rápido → órbita elíptica
```

---

## Roadmap

- [ ] Integrador RK4
- [ ] Visualización Pygame animada
- [ ] Gráficas de altitud y velocidad
- [ ] Sistema Tierra-Luna (dos cuerpos)
- [ ] NRHO — Near Rectilinear Halo Orbit (órbita de CAPSTONE)
- [ ] Control interactivo de condiciones iniciales
- [ ] Exportar trayectoria a CSV

---

## Inspiración

El proyecto replica la pantalla de mission control de la misión **CAPSTONE** de la NASA (2022), el primer satélite en probar la órbita lunar NRHO que usará la Gateway — la futura estación espacial lunar.

---

## Stack

- **Python 3.10+**
- **Pygame** — visualización y animación
- **Matplotlib** — gráficas de parámetros
- **NumPy** — operaciones vectoriales

---

## Licencia

MIT
