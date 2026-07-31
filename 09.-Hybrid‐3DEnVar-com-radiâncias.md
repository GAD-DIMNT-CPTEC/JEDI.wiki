## Hybrid-3DEnVar com radiâncias

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir hybrid-3denvar
cd hybrid-3denvar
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

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/background_240km/2018041418/mpasout.2018-04-15_00.00.00.nc templateFields.10242.nc

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/ensemble .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/B_Matrix .

ln -s ../localization ./BUMP_files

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
cp /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/3dhyb.yaml .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/run_3dhyb.csh .

cp run_3dhyb.csh run_3dhyb.sh
```

>[!Warning]
> Alterar no namelist `3dhyb.yaml` o caminho para os arquivos do ensemble:
> ```
> sed -i "s,..\/ensemble,.\/ensemble,g" 3dhyb.yaml 
> ```

> [!Warning]
> Nesta etapa, utilizar o seguinte script:
> 
> ```
> #! /bin/bash -x
> #PBS -j oe
> #PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/run_3dhyb.out
> #PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
> #PBS -l walltime=00:30:00
> #PBS -N hybrid-3denvar
> #PBS -q pesqhigh
> 
> export bundle_dir=/p/projetos/monan_das/carlos.bastarz/SPACK/eder/build_mpas-bundle_3.0.2
> export LD_LIBRARY_PATH=${bundle_dir}/lib:$LD_LIBRARY_PATH
> export GFORTRAN_CONVERT_UNIT='big_endian:101-200'
> 
> export OMP_NUM_THREADS=1
> 
> module --force purge 2>/dev/null || module purge
> 
> export STACK_ROOT=/p/projetos/monan_das/ss/work/spack-stack-inpe-test-release-2.1-gcc12/spack-stack
> export STACK_ENV_NAME=jaci-mpas-jedi-gcc12-craympich
> export STACK_MODULE_ROOT=${STACK_ROOT}/envs/${STACK_ENV_NAME}/modules
> export STACK_ENV_MODULE=cray-mpich/8.1.31/none/none/jedi-mpas-env/1.0.0
> 
> source ${STACK_ROOT}/configs/sites/tier2/jaci/setup.sh
> 
> module use ${STACK_MODULE_ROOT}
> module load ${STACK_ENV_MODULE}
> 
> export CC=cc
> export CXX=CC
> export FC=ftn
> export MPICC=cc
> export MPICXX=CC
> export MPIFC=ftn
> 
> ulimit -s unlimited
> ulimit -v unlimited
> 
> cd $PBS_O_WORKDIR
> 
> /opt/cray/pals/1.6/bin/mpiexec ${bundle_dir}/bin/mpasjedi_variational.x ./3dhyb.yaml ./mpasjedi_3dhyb.log
> 
> exit 0
> ```

> [!Note]
> Fazer as adaptações necessárias para o seu usuário.

```
qsub run_3dhyb.sh
```

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpas_jedi_tutorial/obs_ioda/2018041500/graphics/standalone/plot_cost_grad.py .

cp /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_analysis_increment.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate
```

> [!Warning]
> Alterar no script `plot_cost_grad.py` o nome do arquivo de log:
> 
> ```
> sed -i "s,jedi.log,mpasjedi_3dhyb.log,g" plot_cost_grad.py
> ```

```
python plot_cost_grad.py

python plot_analysis_increment.py

cd graphics/standalone/

python plot_diag.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Warning]
> Problema na saída do script `plot_diag.py`:
> 
> ```
> python plot_diag.py
> Processing  da_satwind
> Working on  windEastward
> Saving figure to RMSofOMM_da_satwind_windEastward.png
> Saving figure to RMSofObsError_da_satwind_windEastward.png
> Working on  windNorthward
> Saving figure to RMSofOMM_da_satwind_windNorthward.png
> Saving figure to RMSofObsError_da_satwind_windNorthward.png
> Processing  da_aircraft
> Working on  specificHumidity
> Saving figure to RMSofOMM_da_aircraft_specificHumidity.png
> Saving figure to RMSofObsError_da_aircraft_specificHumidity.png
> Working on  windEastward
> Saving figure to RMSofOMM_da_aircraft_windEastward.png
> Saving figure to RMSofObsError_da_aircraft_windEastward.png
> Working on  airTemperature
> Saving figure to RMSofOMM_da_aircraft_airTemperature.png
> Saving figure to RMSofObsError_da_aircraft_airTemperature.png
> Working on  windNorthward
> Saving figure to RMSofOMM_da_aircraft_windNorthward.png
> Saving figure to RMSofObsError_da_aircraft_windNorthward.png
> Processing  da_sfc
> Working on  stationPressure
> Processing  da_sondes
> Working on  specificHumidity
> Saving figure to RMSofOMM_da_sondes_specificHumidity.png
> Saving figure to RMSofObsError_da_sondes_specificHumidity.png
> Working on  windEastward
> Saving figure to RMSofOMM_da_sondes_windEastward.png
> Saving figure to RMSofObsError_da_sondes_windEastward.png
> Working on  airTemperature
> Saving figure to RMSofOMM_da_sondes_airTemperature.png
> Saving figure to RMSofObsError_da_sondes_airTemperature.png
> Working on  windNorthward
> Saving figure to RMSofOMM_da_sondes_windNorthward.png
> Saving figure to RMSofObsError_da_sondes_windNorthward.png
> Processing  da_gnssroref
> Working on  atmosphericRefractivity
> Saving figure to RMSofOMM_da_gnssroref_atmosphericRefractivity.png
> Saving figure to RMSofObsError_da_gnssroref_atmosphericRefractivity.png
> Processing  da_amsua_n18
> Working on  brightnessTemperature
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> WARNING in scatter_one2ones: all(XVAL/YVAL) are non-finite; skipping this dataset
> Traceback (most recent call last):
> File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/graphics/standalone/plot_diag.py", line 973, in <module>
> if __name__ == '__main__': main()
> ^^^^^^
> File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/graphics/standalone/plot_diag.py", line 971, in main
> readdata()
> File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/graphics/standalone/plot_diag.py", line 581, in readdata
> scatter_verification(
> File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/graphics/standalone/plot_diag.py", line 804, in scatter_verification
> stat = scatter_one2ones(
> ^^^^^^^^^^^^^^^^^
> File "/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/hybrid-3denvar/graphics/standalone/plot_diag.py", line 959, in scatter_one2ones
> tick.label.set_fontsize(5)
> ^^^^^^^^^^
> AttributeError: 'XTick' object has no attribute 'label'. Did you mean: '_label'?
> ```

> [!Note]
> Exemplo de saída:
> 
> ```
> display costgrad.png
> ```
> 
> <img width="1192" height="871" alt="Image" src="https://github.com/user-attachments/assets/1c9f2ee7-ad04-4a53-92bc-d862d770d0a3" />
> 
> ```
> display figure_increment_uReconstructZonal_10.png
> ```
> 
> <img width="1416" height="830" alt="Image" src="https://github.com/user-attachments/assets/eadb21ea-890d-42b6-9915-1ee9fcf08caa" />
> 
> ```
> display RMSofOMM_da_aircraft_airTemperature.png
> ```
> 
> <img width="1491" height="862" alt="Image" src="https://github.com/user-attachments/assets/360d0748-01a4-4381-8bb6-76392af2fc20" />