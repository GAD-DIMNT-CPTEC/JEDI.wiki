# Gerar background com uma inicialização fria (cold-start)
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir 3dvarCyclingDA
cd 3dvarCyclingDA
mkdir CyclingFC
mkdir CyclingDA

Entrar em  CyclingFC:
cd CyclingFC
mkdir 2018041418
cd 2018041418

export thisValidDate=2018041418
export thisMPASFileDate=2018-04-14_18.00.00
export thisMPASNamelistDate=2018-04-14_18:00:00
export nextMPASFileDate=2018-04-15_00.00.00

ln -s /p/projetos/monan_das/liviany.viana/testeEder/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_namelist_stream_physics_files/x1.10242.invariant.nc .
ln -s /p/projetos/monan_das/liviany.viana/testeEder/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/cyclingDA/init/${thisValidDate}/x1.10242.init.${thisMPASFileDate}.nc ./mpasin.${thisMPASFileDate}.nc


