## 3DVar com radiâncias

``` 
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir 3dvar
cd 3dvar
``` 

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*TBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DATA .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.graph.info.part.64 .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/streams.atmosphere_240km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.control .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.background .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.analysis .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.ensemble .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/namelist.atmosphere_240km .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc bg.2018-04-15_00.00.00.nc
cp bg.2018-04-15_00.00.00.nc an.2018-04-15_00.00.00.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.invariant.nc .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc 
templateFields.10242.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/B_Matrix .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/crtm_coeffs_v3 .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/keptvars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/geovars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/obsop_name_map.yaml .

ln -s ../obs_ioda/2018041500/aircraft_obs_2018041500.h5 .
ln -s ../obs_ioda/2018041500/gnssro_obs_2018041500.h5 .
ln -s ../obs_ioda/2018041500/satwind_obs_2018041500.h5 .
ln -s ../obs_ioda/2018041500/sfc_obs_2018041500.h5 .
ln -s ../obs_ioda/2018041500/sondes_obs_2018041500.h5 .
ln -s ../obs_ioda/2018041500/amsua_n18_obs_2018041500.h5 .
``` 

Script de submissão e namelist:

``` 
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/3dvar.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_3dvar.csh .

cp run_3dvar.csh run_3dvar.sh
``` 

[!Warning]
Nesta etapa, utilizar o seguinte script:

```
#! /bin/bash -x
#PBS -j oe
#PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3denvar/run_3denvar.out
#PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
#PBS -l walltime=00:30:00
#PBS -N 3dvar
#PBS -q pesqhigh

export bundle_dir=/p/projetos/monan_das/carlos.bastarz/SPACK/eder/build_mpas-bundle_3.0.2
export LD_LIBRARY_PATH=${bundle_dir}/lib:$LD_LIBRARY_PATH
export GFORTRAN_CONVERT_UNIT='big_endian:101-200'

export OMP_NUM_THREADS=1

module --force purge 2>/dev/null || module purge

export STACK_ROOT=/p/projetos/monan_das/ss/work/spack-stack-inpe-test-release-2.1-gcc12/spack-stack
export STACK_ENV_NAME=jaci-mpas-jedi-gcc12-craympich
export STACK_MODULE_ROOT=${STACK_ROOT}/envs/${STACK_ENV_NAME}/modules
export STACK_ENV_MODULE=cray-mpich/8.1.31/none/none/jedi-mpas-env/1.0.0

source ${STACK_ROOT}/configs/sites/tier2/jaci/setup.sh

module use ${STACK_MODULE_ROOT}
module load ${STACK_ENV_MODULE}

export CC=cc
export CXX=CC
export FC=ftn
export MPICC=cc
export MPICXX=CC
export MPIFC=ftn

ulimit -s unlimited
ulimit -v unlimited

cd $PBS_O_WORKDIR

/opt/cray/pals/1.6/bin/mpiexec ${bundle_dir}/bin/mpasjedi_variational.x ./3dvar.yaml ./mpasjedi_3dvar.log

exit 0
``` 

[!Note]
Fazer as adaptações necessárias para o seu usuário.

```
qsub run_3dvar.sh
``` 

Plotagem dos resultados:

``` 
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/4denvar

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/graphics/standalone/plot_cost_grad.py .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_analysis_increment.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate
```

[!Warning]
Alterar no script `plot_cost_grad.py` o nome do arquivo de log:

```
sed -i "s,jedi.log,mpasjedi_3dvar.log,g" plot_cost_grad.py
```

``` 
python plot_cost_grad.py

python plot_analysis_increment.py

cd graphics/standalone/

python plot_diag.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
``` 

[!Warning]
Problema na execução do script `plot_analysis_increment.py`:

```
python plot_analysis_increment.py
[ 26.56505   26.56505   90.       ... -51.354534 -53.24266  -53.24266 ]
-179.94101 179.98477
[0. 0. 0. ... 0. 0. 0.]
0.0 0.0
Traceback (most recent call last):
File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3dvar/plot_analysis_increment.py", line 40, in <module>
cont=plt.tricontourf(lons, lats, data, transform=ccrs.PlateCarree())
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/pyplot.py", line 4432, in tricontourf
__ret = gca().tricontourf(*args, **kwargs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/tri/_tricontour.py", line 270, in tricontourf
return TriContourSet(ax, *args, **kwargs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/tri/_tricontour.py", line 29, in __init__
super().__init__(ax, *args, **kwargs)
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/contour.py", line 729, in __init__
kwargs = self._process_args(*args, **kwargs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/tri/_tricontour.py", line 45, in _process_args
tri, z = self._contour_args(args, kwargs)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/none/none/python-venv-1.0-34756rd/lib/python3.11/site-packages/matplotlib/tri/_tricontour.py", line 59, in _contour_args
raise ValueError('z array must have same length as triangulation x'
ValueError: z array must have same length as triangulation x and y arrays
```

[!warning]
Problema na execução do script `plot_diag.py`:

```
python plot_diag.py
Traceback (most recent call last):
File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3dvar/graphics/standalone/plot_diag.py", line 13, in <module>
import basic_plot_functions
File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3dvar/graphics/standalone/../basic_plot_functions.py", line 39, in <module>
cmGray     = plt.cm.get_cmap("gist_gray")
^^^^^^^^^^^^^^^
AttributeError: module 'matplotlib.cm' has no attribute 'get_cmap'
```

[!Note]
Exemplo do saída:

```
display costgrad.png
```