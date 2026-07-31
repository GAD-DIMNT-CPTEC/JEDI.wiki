## HofX

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial

mkdir hofx
cd hofx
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

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.invariant.nc .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.10242.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc bg.2018-04-15_00.00.00.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/aircraft_obs_2018041500.h5 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/gnssro_obs_2018041500.h5 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/satwind_obs_2018041500.h5 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/sfc_obs_2018041500.h5 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/sondes_obs_2018041500.h5 .
```

Script de submissão e namelist:

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/hofx3d.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_hofx3d.csh .

cp run_hofx3d.csh run_hofx3d.sh
```

> [!Warning]
> Nesta etapa, utilizar o seguinte script:
>
>```
>#! /bin/bash -x
>#PBS -j oe
>#PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hofx/run_hofx3d.out 
>#PBS -l nodes=1:ppn=64
>#PBS -l mem=480gb
>#PBS -l walltime=00:30:00
>#PBS -N testhofx3d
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
>/opt/cray/pals/1.6/bin/mpiexec -np 64 ${bundle_dir}/bin/mpasjedi_hofx3d.x ./hofx3d.yaml ./mpasjedi_hofx3d.log
>
>exit 0
>```

> [!Note]
> Fazer as adaptaçoes necessarias para o seu usuario.

```
qsub run_hofx3d.sh
```

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hofx

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cd graphics/standalone

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate

python plot_diag.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Note]
> Exemplo de saída:
>
>```
>display distri_windEastward_hofx_aircraft_omb_allLevels.png
>```
><img width="1409" height="903" alt="Image" src="https://github.com/user-attachments/assets/62eb4ed9-1cb4-48d7-abdb-7df315576326" />