## Arquivos de localização do BUMP

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir -p localization
cd localization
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
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.10242.nc
```

Script de submissão e namelist:

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/bumploc.yaml
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_bumploc.csh .

cp run_bumploc.csh run_bumploc.sh
```

> [!Warning]
> Nesta etapa, utilizar o seguinte script:
>
>```
>#! /bin/bash -x
>#PBS -j oe
>#PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/localization/run_bumploc.out 
>#PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
>#PBS -l walltime=00:30:00
>#PBS -N bumploc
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
>/opt/cray/pals/1.6/bin/mpiexec ${bundle_dir}/bin/mpasjedi_error_covariance_toolbox.x ./bumploc.yaml ./mpasjedi_bumploc.log
>
>exit 0
>```

> [!Note]
> Fazer as adaptaçoes necessarias para o seu usuario.

```
qsub run_bumploc.sh
```

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/localization

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_bumploc.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate

python plot_bumploc.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Note]
> Exemplo de saída:
>
>```
>display figure_bumploc.png
>```
><img width="1442" height="851" alt="Image" src="https://github.com/user-attachments/assets/368cda68-9fb6-46e4-abaa-c358dbc75d62" />