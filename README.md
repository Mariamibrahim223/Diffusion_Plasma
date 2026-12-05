# Plasma Physics Project Notebooks

Each notebook opens with the theory, then the code, then the figures.

## `single-particle-motion/`: charged particles in electromagnetic fields (Boris method)
`01` Boris integrator · `02` uniform B · `03` E×B drift · `04` grad-B drift · `05` curvature drift · `06` magnetic mirror · `07` non-uniform E · `08` time-varying B  
Shared code: `single_particle.py`

## `diffusion/`: diffusion in a plasma (finite differences)
`01` diffusion of ions and electrons · `02` ambipolar diffusion

## Running
```
pip install numpy matplotlib jupyter
```
Open a notebook from inside its own folder so that it can import the shared `.py` file.
