# Explorador del espacio de estados de un qubit en la esfera de Bloch

Simulador interactivo, hecho con **Qiskit**, que anima la evolución del estado de un qubit sobre la **esfera de Bloch** cuando se le aplican puertas cuánticas de un qubit.

Proyecto desarrollado como *Actividad 1* de la asignatura de Computación Cuántica del Máster en Computación Cuántica.

![Secuencia H S H S† partiendo de |0⟩](figures/sim_ej1.png)

## Qué hace

- **Estado inicial configurable** de dos formas:
  - por ángulos: $|\psi\rangle = \cos\frac{\theta}{2}|0\rangle + e^{i\phi}\sin\frac{\theta}{2}|1\rangle$
  - por amplitudes: $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ (se normaliza automáticamente)
- **Animación de cada puerta** como rotación $R_{\hat n}(\varphi) = e^{-i\varphi\,\hat n\cdot\vec\sigma/2}$ alrededor de su eje en la esfera, con la estela de la trayectoria.
- **Puertas disponibles:** `I`, `H`, `X`, `Y`, `Z`, `S`, `T`, `V` (=√X) y sus adjuntas `S†`, `T†`, `V†`.
- **Coherente con Qiskit:** cada fotograma intermedio se calcula con `Statevector`, y el estado final se obtiene aplicando la puerta real (`Statevector.evolve`), que se va añadiendo a un `QuantumCircuit`.
- **Interfaz con `ipywidgets`:** botones para cada puerta, `Reset`, `Borrar estela` y deslizadores para el punto de vista (azimut y elevación).
- Ejecución de secuencias completas con `sim.play("H S T V X ...")`.

## Ejemplos

| Secuencia | Resultado |
|---|---|
| `T T` frente a `S` | ![T T](figures/sim_TT.png) |
| `S` sobre $|+\rangle$ (llega a $|+i\rangle$, igual que `T T`) | ![S](figures/sim_S.png) |
| `V V` frente a `X` | ![V V](figures/sim_VV.png) |
| `X` | ![X](figures/sim_X.png) |
| `H` sobre un estado por amplitudes | ![H](figures/sim_amp_H.png) |
| Estado genérico: `S`/`T` conservan *z*, `V`/`X` conservan *x* | ![genérico](figures/sim_estado_generico.png) |
| Secuencia larga `H S T V X Y Z S† T† V†` | ![larga](figures/sim_larga.png) |

Lo que se comprueba con estos ejemplos:

- $H\,S\,H\,S^\dagger|0\rangle$ lleva al estado $|-\rangle$.
- $T^2 = S$ y $V^2 = X$: ambos caminos acaban en el mismo punto de la esfera.
- Una puerta seguida de su adjunta devuelve el vector al punto de partida.
- Las rotaciones en torno a *z* (`S`, `T`) conservan la altura *z*; las rotaciones en torno a *x* (`V`, `X`) conservan la componente *x*.

## Estructura

```
.
├── notebooks/
│   └── bloch_sphere_explorer.ipynb   # Teoría, implementación y simulador
├── figures/                          # Capturas de las simulaciones
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

```bash
git clone https://github.com/acardiels/bloch-sphere-qubit-explorer.git
cd bloch-sphere-qubit-explorer

python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab notebooks/bloch_sphere_explorer.ipynb
```

Al ejecutar la celda del estado inicial, el notebook pregunta si quieres definirlo por ángulos (opción `A`) o por amplitudes (opción `B`).

> **Nota:** la interfaz interactiva usa `ipywidgets`, así que GitHub no puede mostrarla en la vista previa del notebook. Hay que ejecutarlo en local (JupyterLab, VS Code…) para usar los botones y la animación.

## Tecnologías

Python · Qiskit · NumPy · Matplotlib · ipywidgets · Jupyter
