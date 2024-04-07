## Iterative crack tip correction
The line intercept method can only give an estimate of the crack tip position as it is sensitive to the threshold value `eps_vm_threshold`. Whereas, the machine learning-based crack detection is generally very effective, it is still advisable to perform a crosscheck in certain cases to ensure accuracy. Therefore, we use the iterative crack tip correction algorithm for further adjustment, which is based on the Williams series coefficients of the crack tip field. This method was proposed by Réthoré ([Réthoré '15](https://doi.org/10.1002/nme.4905)) and incorporates even negative Williams series terms, also known as super-singular terms, to find the position of the crack tip under pure mode I loading: $d_{x}=-2 \cdot \frac{A_{-1}}{A_{1}}$. To find a correction formula also in the y-direction and for mixed mode loading, we used a deep symbolic regression technique ([Melching et al. '24](https://arxiv.org/abs/2403.10320), [Code](https://github.com/dlr-wf/crack_tip_correction_symbolic_regression)). 

In the following, we want to optimise the crack tip position based on the first estimation of the line intercept method. To do this, we need to import and initialise the method.

```python
from crackpy.crack_detection.correction import CrackTipCorrection
correction = CrackTipCorrection(data, cd.crack_tip, cd.crack_angle, material)
```

Then define the properties for the crack tip field fit:

```python
from crackpy.fracture_analysis.optimization import OptimizationProperties
opt_props = OptimizationProperties(
    angle_gap=10,
    min_radius=3,
    max_radius=8,
    tick_size=0.1,
    terms=[-1, 0, 1, 2]
)
```

And start the iterative crack tip correction:

```python
crack_tip_corr = correction.correct_crack_tip(
    opt_props,
    max_iter=100,
    step_tol=0.005,
    damper=1,
    method='symbolic_regression',
    verbose=True,
    plot_intermediate_results=True,
    cd=cd,
    folder=os.path.join(OUTPUT_PATH, 'crack_tip_correction')
)
```

Finally, we can plot the results:

```python
cd.plot(fname=NODEMAP_FILE[:-4] + '.png', folder=os.path.join(OUTPUT_PATH, 'crack_tip_correction'),
        crack_tip_results=results_corr, fmax=material.sig_yield)
```

This is an example of high-resolution digital image correlation data of the plastic zone of a fatigue crack in AA2024-T3 aluminium alloy:
| <img src="https://github.com/dlr-wf/crackpy/assets/106669240/506f51b6-6f26-4cbf-8ce3-023a3def15e4" alt="Convergence animation" /> | <img src="https://github.com/dlr-wf/crackpy/assets/106669240/ce60fdbe-3879-4cd6-8fb0-6a5bff4a92de" alt="convergence plot"/> |
|:-----------------------------------:|:----------------------------------------:|
|   **Convergence animation**         |            **Convergence plot**          |

