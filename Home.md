Welcome to the photo-reconstruction wiki!

Project Github link: [here](https://github.com/MGH-LEMoN/photo-reconstruction)

Path on calico: `/space/calico/1/users/Harsha/photo-reconstruction`

### Setting up the project:
Please refer to the [setup](https://github.com/MGH-LEMoN/photo-reconstruction/blob/main/init.sh) script.

Python Environment:
* Option 1. Build your own using the [requirements](https://github.com/MGH-LEMoN/photo-reconstruction/blob/main/requirements.txt) file.
* Option 2. Source my environment- `source /space/calico_001/users/Harsha/venvs/recon-venv/bin/activate`
* Option 3: Source freesurfer `source /usr/local/freesurfer/nmr-dev-env-bash`

NOTE 01: If you source freesurfer, use `fspython` instead of `python` wherever appropriate.

NOTE 02 (important): Before running this project, please add the project directory to the `PYTHONPATH` environment variable as follows:

`export PYTHONPATH=/space/calico/1/users/Harsha/photo-reconstruction`

_Directory Structure:_ (followed by a description of contents)

<img width="187" alt="image" src="https://user-images.githubusercontent.com/9400767/235132480-ba989dd2-9e2f-4652-9881-1548c1b9f997.png">

> _**data**_
* _4harshaHCP_ - HCP data to quantify reconstruction error on synthetic data.
* _prob_atlases_ - Atlas templates for the population. Copy of `/cluster/vive/prob_atlases`
* _uw_photo_ - Subset of `/cluster/vive/UW_photo_recon`

> _**ext**_ - External modules used in the project
* _lab2im_ - `utils.py` is an exact copy of lab2im/utils.py from SynthSeg. Some functions that are dependent on tensorflow/keras have been commented out.


> _**init.sh**_ - Shell script to setup the project in your home directory

> _**trash**_ - I often maintain a `trash` directory in every project to avoid accidents.

> _**photo_reconstruction**_
* _LBFGS.py_ - Optimizer for the reconstruction model.
* _versatile_reg_network.py_ - Pytorch model with reconstruction objective

> _**requirements.txt**_ - Requirements file for building the environment

> _**results**_
* _hcp-results-20220912_ - The most up-to-date results from the HCP simulation.
* _uw_gt_map.csv_ - Index of the ground truth slice for UW data (1-indexing for MATLAB). For more information, please refer to [this page](https://github.com/MGH-LEMoN/photo-reconstruction/wiki/Index-of-GT-slices)
* _output_gt_slice_idx_hard.txt_ - Index of the ground truth slice for UW data (0-indexing for Python)

> _**scripts**_
* _3d_photo_reconstruction.py_ - A local copy* of [mri_3d_photo_recon](https://github.com/freesurfer/freesurfer/blob/dev/mri_3d_photo_recon/mri_3d_photo_recon) but with extra flags to simulate various skips. *Currently, this script is lagging `mri_3d_photo_recon` (but not too far behind).
* _hcp_replicate_photos.py_ - Script to simulate the HCP experiment. Please take a look at experiment 1 in the paper for more information
* _hcp_registration_error.py_ - Script to calculate and plot (boxplot) reconstruction error on the data simulated in the above script. Before running this script, you have to run `make hcp_recon`. Please refer to the `Makefile` for more information.
*  _fig-recon-error.ipynb_ - This notebook is a modified copy of the plotting function from _hcp_registration_error.py_ to plot the final figure used in the manuscript.
* _*.m_ - For information on the Matlab scripts, please talk to Eugenio. He can explain them better.

> _**submit.sh**_ - SLURM submission script




