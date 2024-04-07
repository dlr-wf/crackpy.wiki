Install CrackPy using the GOM Aramis Professional v2020 internal Python. You should then be able to import CrackPy in the Aramis Scripting Editor. 

We use the module to:
- detect crack tips
- calculate actual SIFs
- export results to txt
- export results to vtk
- convert nodemap & connection files to vtk

# 1. Define names and initialize a GOM Project in CrackPy

```python
# imports
import gom
import crackpy.dic_control.utils as aramis_utils
from crackpy.structure_elements.material import Material

# name definition
PROJECT_NAME = "my_project" 
SPECIMEN_NAME = "this_specimen"  
EXPERIMENT_NAME = "this_experiment"  

# Initialization

material = Material(E=72000, nu_xy=0.33, sig_yield=350.0)
gom_project = aramis_utils.DicToCrackPy(gom_app=gom.app, gom_script=gom.script, project_name=PROJECT_NAME, specimen_name=SPECIMEN_NAME, experiment_name=EXPERIMENT_NAME, material=material)
```

# 2. Setup crack detection and detect actual crack tips

The interpolation size should fit into the specimen, i.e. must not be larger than the specimen. The offset defines the distance between origin (in the gom project) and left edge of the interpolation area.

```python
# new imports
import os

# setup detection
gom_project.setup_cracktip_detection(side="right", interp_size=25.0, offset=(5.0, 0.0), export_folder=os.path.join("path","to","folder"), crack_path_radius=70)
# with interp_size, offset in mm, export_folder the rel. path from the aramis project, crack_path_radius in px

# detection of crack tip in current stage
crack_tip = gom_project.detect_actual_crack_tip() 
```

# 3. Calculate the SIFs for the actual stage

```python
sifs = gom_project.calc_actual_sifs(cr_info=crack_tip, int_props="auto")
```

# 4. Export stages

For export, stages have to be defined that should be exported, i.e. either "all" or a list of stages (counting from 0). **Make sure that all stages are set active**. Otherwise, the indexing of stages is probably wrong.

```python
stages="all"
gom_project.export_data(stage_indxs=stages) # exports to a folder named 'aramis_to_txt'. But you can also add the keyword export_folder="name_you_whish" 
```

or to vtk

```python
stages="all"
gom_project.export_data_to_vtk(stage_indxs=stages) # exports to a folder named 'aramis_to_vtk'
```

# 5. Define value elements

```python
gom_project.define_value_element(name="CrackTipX", dtype="float", unit = "LENGTH")
gom_project.define_value_element(name="CrackTipY", dtype="float", unit = "LENGTH")
gom_project.define_value_element(name="CrackAngle", dtype="float", unit = "ANGLE")'
```

Next, value elements can be filled with values per stage or constantly over all stages

```python
gom_project.write_to_value_element(name="CrackTipX", stage_indx ="actual",value=float(crack_tip.crack_tip_x), is_constant=False)
```

We recommend the following naming conventions for compatibility with other CrackPy modules:

```
Load: 'force',
Cycles: 'cycles',
Displacements: 'displacement',
Potential: 'potential',
Projected Crack Length: 'cracklength',
Time Stamp: 'time',
DMS: 'dms_1', 'dms_2', ... 
```

# 6. Convert nodemap & connection files to vtk
The exported nodemap.txt and connection.txt files from the GOM Aramis system can also be subsequently converted into the vtk ([Visualization Toolkit](https://kitware.github.io/vtk-examples/site/VTKFileFormats/)) format. Simply use the following code:

```python
# Imports
import os
from crackpy.fracture_analysis.data_processing import InputData
from crackpy.structure_elements.data_files import Nodemap
from crackpy.structure_elements.material import Material

# Settings
NODEMAP_FILE = 'Dummy2_WPXXX_DummyVersuch_2_dic_results_1_53.txt'
CONNECTION_FILE = 'Dummy2_WPXXX_DummyVersuch_2_dic_results_1_53_connections.txt'
NODEMAP_PATH = os.path.join('..', '..', 'test_data', 'crack_detection', 'Nodemaps')
CONNECTION_PATH = os.path.join('..', '..', 'test_data', 'crack_detection', 'Connections')
OUTPUT_PATH = os.path.join('..', '..', 'test_data', 'crack_detection', 'output', 'vtk')

# Get nodemap data
nodemap = Nodemap(name=NODEMAP_FILE, folder=NODEMAP_PATH)
material = Material(E=72000, nu_xy=0.33, sig_yield=350)
data = InputData(nodemap)
data.set_connection_file(CONNECTION_FILE, folder=CONNECTION_PATH)
data.calc_stresses(material)
data.calc_eps_vm()
mesh = data.to_vtk(OUTPUT_PATH)
```
The "data.to_vtk" method generates a vtk file or "pyvista.UnstructuredGrid" object containing mesh and facet data for analysis and visualisation of DIC results. The facet data includes displacement ( $u_{\mathrm{x}}$, $u_{\mathrm{y}}$, $u_{\mathrm{z}}$ ) and total strain data ( $\varepsilon_{\mathrm{xx}}$, $\varepsilon_{\mathrm{yy}}$, $\varepsilon_{\mathrm{xy}}$, $\varepsilon_{\mathrm{vm}}$, $\varepsilon_{\mathrm{1}}$, $\varepsilon_{\mathrm{2}}$ ) as well as stress data computed by Hooke's law ( $\sigma_{\mathrm{xx}}$, $\sigma_{\mathrm{yy}}$, $\sigma_{\mathrm{xy}}$, $\sigma_{\mathrm{vm}}$, $\sigma_{\mathrm{1}}$, $\sigma_{\mathrm{2}}$ ).

Plotting the mesh in Python is then fairly straightforward.
```python
mesh.plot(scalars='eps_vm [%]',
          clim=[0, 0.5],
          cpos='xy',
          cmap='jet',
          show_bounds=True,
          lighting=True,
          show_scalar_bar=True,
          scalar_bar_args={'vertical': True},
          screenshot='eps_vm.png',
          off_screen=True
          )
```
![PyVista_nodemap](https://user-images.githubusercontent.com/106669240/215292468-29c1432c-b443-4826-818e-d7b20d3b367c.JPG)


A simple example of a vtk file imported into [ParaView](https://www.paraview.org/) is shown below.
![ParaView_vtk](https://user-images.githubusercontent.com/106669240/215116551-a672a851-462f-4207-97df-104a5a0cf5ad.PNG)


The mesh can also be plotted using [matplotlib](https://matplotlib.org/).

```python
import matplotlib.pyplot as plt
import matplotlib.tri as mtri
from mpl_toolkits.axes_grid1 import make_axes_locatable
import numpy as np

fmin = 0
fmax = 0.5
num_colors = 120
contour_vector = np.linspace(fmin, fmax, num_colors, endpoint=True)
label_vector = np.linspace(fmin, fmax, 6, endpoint=True)

plt.clf()
fig = plt.figure(1)
ax = fig.add_subplot(111)
triang = mtri.Triangulation(data.coor_x, data.coor_y, data.connections[:, 2:])
plot = ax.tricontourf(triang, data.eps_vm * 100.0, contour_vector, cmap='jet', extend='max')
divider = make_axes_locatable(ax)
cax = divider.append_axes("right", size="5%", pad=0.2)
fig.colorbar(plot, ticks=label_vector, cax=cax, label='Von Mises eqv. strain [%]')
ax.legend(loc='upper right')
ax.set_xlabel('x [mm]')
ax.set_ylabel('y [mm]')
ax.axis('image')
ax.tick_params(axis='x', pad=15)
plt.savefig(os.path.join(OUTPUT_PATH, f"{NODEMAP_FILE[:-4]}.png"), bbox_inches='tight')
```
![Dummy2_WPXXX_DummyVersuch_2_dic_results_1_53_mpl](https://github.com/dlr-wf/crackpy/assets/106669240/e9c65918-9ecd-45fe-850a-326317932bce)

