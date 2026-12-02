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

Capturas del simulador. La línea inferior de cada imagen muestra el estado final y su vector de Bloch; la estela naranja es la trayectoria seguida.

**Secuencia H S H S† partiendo de |0⟩ → |−⟩** (imagen de cabecera): el vector recorre |+⟩ → |+i⟩ → |−i⟩ → |−⟩.

**T² = S:** partiendo de |+⟩, aplicar `T` dos veces y aplicar `S` una vez lleva al mismo punto, |+i⟩.

<table>
  <tr>
    <th><code>T T</code> sobre |+⟩</th>
    <th><code>S</code> sobre |+⟩</th>
  </tr>
  <tr>
    <td><img src="figures/sim_TT.png" width="380" alt="T T sobre |+⟩"></td>
    <td><img src="figures/sim_S.png" width="380" alt="S sobre |+⟩"></td>
  </tr>
</table>

**V² = X:** partiendo del mismo estado genérico, `V V` y `X` acaban en el mismo punto de la esfera, Bloch (0.720, −0.604, −0.342).

<table>
  <tr>
    <th><code>V V</code></th>
    <th><code>X</code></th>
  </tr>
  <tr>
    <td><img src="figures/sim_VV.png" width="380" alt="V V sobre un estado genérico"></td>
    <td><img src="figures/sim_X.png" width="380" alt="X sobre un estado genérico"></td>
  </tr>
</table>

**Estado inicial por amplitudes y secuencias largas:**

<table>
  <tr>
    <th>Estado inicial |0⟩</th>
    <th><code>H</code> sobre un estado definido por amplitudes</th>
    <th>Secuencia larga de varias puertas</th>
  </tr>
  <tr>
    <td><img src="figures/sim_estado_generico.png" width="260" alt="Estado inicial |0⟩"></td>
    <td><img src="figures/sim_amp_H.png" width="260" alt="H sobre un estado definido por amplitudes"></td>
    <td><img src="figures/sim_larga.png" width="260" alt="Secuencia larga de puertas"></td>
  </tr>
</table>

Con el simulador también se pueden comprobar las demás propiedades del enunciado:

- Una puerta seguida de su adjunta (`S S†`, `T T†`, `V V†`) devuelve el vector al punto de partida.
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
