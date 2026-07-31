## 3DEnVar 240km

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir 3denvar
cd 3denvar
```

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*TBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DATA .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.graph.info.part.64 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/namelist.atmosphere_240km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/streams.atmosphere_240km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.analysis .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.background .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.control .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.ensemble .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/geovars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/keptvars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/obsop_name_map.yaml .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.invariant.nc .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.10242.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc bg.2018-04-15_00.00.00.nc

cp /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc an.2018-04-15_00.00.00.nc

ln -sf ../localization ./BUMP_files

ln -s ../obs_ioda/2018041500/aircraft_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/gnssro_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/satwind_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/sfc_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/sondes_obs_2018041500.h5  .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/ensemble .
```

Script de submissão e namelist:

```
cp  /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/3denvar.yaml .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_3denvar.csh .

cp run_3denvar.csh run_3denvar.sh
```

> [!Warning]
> Alterar no namelist `3denvar.yaml` o caminho para os arquivos do ensemble:
>```
>sed -i "s,..\/ensemble,.\/ensemble,g" 3denvar.yaml 
>```

> [!Warning]
> Nesta etapa, utilizar o seguinte script:
>
>```
>#! /bin/bash -x
>#PBS -j oe
>#PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3denvar/run_3denvar.out 
>#PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
>#PBS -l walltime=00:30:00
>#PBS -N 3denvar
>#PBS -q pesqhigh
>
>export bundle_dir=/p/projetos/monan_das/carlos.bastarz/SPACK/eder/build_mpas-bundle_3.0.2
>export LD_LIBRARY_PATH=${bundle_dir}/lib:$LD_LIBRARY_PATH
>export GFORTRAN_CONVERT_UNIT='big_endian:101-200'
>
>export OMP_NUM_THREADS=1
>
>module --force purge 2>/dev/null || module purge
>
>export STACK_ROOT=/p/projetos/monan_das/ss/work/spack-stack-inpe-test-release-2.1-gcc12/spack-stack
>export STACK_ENV_NAME=jaci-mpas-jedi-gcc12-craympich
>export STACK_MODULE_ROOT=${STACK_ROOT}/envs/${STACK_ENV_NAME}/modules
>export STACK_ENV_MODULE=cray-mpich/8.1.31/none/none/jedi-mpas-env/1.0.0
>
>source ${STACK_ROOT}/configs/sites/tier2/jaci/setup.sh
>
>module use ${STACK_MODULE_ROOT}
>module load ${STACK_ENV_MODULE}
>
>export CC=cc
>export CXX=CC
>export FC=ftn
>export MPICC=cc
>export MPICXX=CC
>export MPIFC=ftn
>
>ulimit -s unlimited
>ulimit -v unlimited
>
>cd $PBS_O_WORKDIR
>
>/opt/cray/pals/1.6/bin/mpiexec ${bundle_dir}/bin/mpasjedi_variational.x ./3denvar.yaml ./mpasjedi_3denvar.log
>
>exit 0
>```

> [!Note]
> Fazer as adaptaçoes necessarias para o seu usuario.

```
qsub run_3denvar.sh
```

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3denvar

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/graphics/standalone/plot_cost_grad.py .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_analysis_increment.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate
```

> [!Warning]
> Alterar no script `plot_cost_grad.py` o nome do arquivo de log:
>```
>sed -i "s,jedi.log,mpasjedi_3denvar.log,g" plot_cost_grad.py 
>```

```
python plot_cost_grad.py

python plot_analysis_increment.py

cd graphics/standalone/

python plot_diag.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Note]
> Exemplo de saída:
>
>```
>display costgrad.png
>```
><img width="1210" height="883" alt="Image" src="https://github.com/user-attachments/assets/43a367b8-11a3-4c79-996e-47858318cf2f" />
>
>```
> display figure_increment_uReconstructZonal_10.png
>```
><img width="1411" height="836" alt="Image" src="https://github.com/user-attachments/assets/a644f0d7-0065-4e59-94ba-362b89c26505" />
>
>```
>display RMSofOMM_da_aircraft_airTemperature.png
>```
><img width="1490" height="865" alt="Image" src="https://github.com/user-attachments/assets/bd9ccc08-a401-429f-a3ad-7927058e5ae6" />

</details>

## 3DEnVar 120-240km (dual-resolution)

<details>

<summary>Expandir</summary>


```
cd 
mkdir 3denvar_120km240km
cd 3denvar_120km240km
```

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*TBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DBL .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/*DATA .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.graph.info.part.64 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.40962.graph.info.part.64 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/namelist.atmosphere_240km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/namelist.atmosphere_120km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/streams.atmosphere_240km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/streams.atmosphere_120km .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.analysis .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.background .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.control .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/stream_list.atmosphere.ensemble .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/geovars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/namelists/keptvars.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/container/mpas-bundle-v3.0.2/mpas-jedi/test/testinput/obsop_name_map.yaml .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.invariant.nc .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.40962.invariant.nc .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.10242.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_120km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.40962.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_120km/2018041418/mpasout.2018-04-15_00.00.00.nc bg.2018-04-15_00.00.00.nc

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_120km/2018041418/mpasout.2018-04-15_00.00.00.nc an.2018-04-15_00.00.00.nc

ln -sf ../localization ./BUMP_files

ln -s ../obs_ioda/2018041500/aircraft_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/gnssro_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/satwind_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/sfc_obs_2018041500.h5  .
ln -s ../obs_ioda/2018041500/sondes_obs_2018041500.h5  .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/ensemble .
```

Script de submissão e namelist:

```
cp  /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/3denvar_120km240km.yaml 3denvar.yaml

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_3denvar.csh .

cp run_3denvar.csh run_3denvar.sh
```

> [!Warning]
> Alterar no namelist `3denvar.yaml` o caminho para os arquivos do ensemble:
>```
>sed -i "s,..\/ensemble,.\/ensemble,g" 3denvar.yaml 
>```

> [!Warning]
> Nesta etapa, utilizar o seguinte script:
>
>```
>#! /bin/bash -x
>#PBS -j oe
>#PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3denvar_120km240km/run_3denvar_120km240km.out 
>#PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
>#PBS -l walltime=00:30:00
>#PBS -N 3denvar_120km240km
>#PBS -q pesqhigh
>
>export bundle_dir=/p/projetos/monan_das/carlos.bastarz/SPACK/eder/build_mpas-bundle_3.0.2
>export LD_LIBRARY_PATH=${bundle_dir}/lib:$LD_LIBRARY_PATH
>export GFORTRAN_CONVERT_UNIT='big_endian:101-200'
>
>export OMP_NUM_THREADS=1
>
>module --force purge 2>/dev/null || module purge
>
>export STACK_ROOT=/p/projetos/monan_das/ss/work/spack-stack-inpe-test-release-2.1-gcc12/spack-stack
>export STACK_ENV_NAME=jaci-mpas-jedi-gcc12-craympich
>export STACK_MODULE_ROOT=${STACK_ROOT}/envs/${STACK_ENV_NAME}/modules
>export STACK_ENV_MODULE=cray-mpich/8.1.31/none/none/jedi-mpas-env/1.0.0
>
>source ${STACK_ROOT}/configs/sites/tier2/jaci/setup.sh
>
>module use ${STACK_MODULE_ROOT}
>module load ${STACK_ENV_MODULE}
>
>export CC=cc
>export CXX=CC
>export FC=ftn
>export MPICC=cc
>export MPICXX=CC
>export MPIFC=ftn
>
>ulimit -s unlimited
>ulimit -v unlimited
>
>cd $PBS_O_WORKDIR
>
>/opt/cray/pals/1.6/bin/mpiexec ${bundle_dir}/bin/mpasjedi_variational.x ./3denvar.yaml ./mpasjedi_3denvar.log
>
>exit 0
>```

```
qsub run_3denvar.sh
```

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/3denvar

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/graphics/standalone/plot_cost_grad.py .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_analysis_increment.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate
```

> [!Warning]
> Alterar no script `plot_cost_grad.py` o nome do arquivo de log:
>```
>sed -i "s,jedi.log,mpasjedi_3denvar.log,g" plot_cost_grad.py 
>```

> [!Warning]
> Alterar no script `plot_analysis_increment.py` o nome do arquivo invariante:
>```
>sed "s,x1.10242.invariant.nc,x1.40962.invariant.nc,g" plot_analysis_increment.py
>```

```
python plot_cost_grad.py

python plot_analysis_increment.py

cd graphics/standalone/

python plot_diag.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Note]
> Exemplo de saída:
>
>```
>display figure_increment_uReconstructZonal_10.png
>```
><img width="1417" height="833" alt="Image" src="https://github.com/user-attachments/assets/cbb27c45-e868-4a6e-972c-58a098b29461" />
>
>```
>display costgrad.png
>```
><img width="1212" height="871" alt="Image" src="https://github.com/user-attachments/assets/a9a378ec-63df-4a44-8fd6-4ccc5a40e791" />
>
>```
>display RMSofOMM_da_aircraft_airTemperature.png
>```
><img width="1501" height="867" alt="Image" src="https://github.com/user-attachments/assets/5581ce96-ad03-4cc7-a5f3-3e2f1866472d" />