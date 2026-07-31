## OMB/OMA dos Experimentos

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2
mkdir omboma_from2experiments
cd omboma_from2experiments
```

```
cp -R /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/omboma_from2experiments/* .

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/generate_stats_omboma.csh .

cp generate_stats_omboma.csh  generate_stats_omboma.sh

ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/advanceCYMDH.py .
```

> [!Warning]
> Nesta etapa, utilizar o seguinte script `generate_stats_omboma.sh`:
> ```
> #! /bin/bash -x
> #PBS -j oe
> #PBS -o /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/omboma_from2experiments/generate_stats_omboma.out
> #PBS -l select=1:ncpus=64:mpiprocs=64:mem=235GB
> #PBS -l walltime=00:30:00
> #PBS -N omboma_from2experiments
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
> source /p/projetos/monan_das/carlos.bastarz/.conda/envs/npl/bin/activate
> 
> export HDF5_DISABLE_VERSION_CHECK=1
> export NUMEXPR_MAX_THREADS=1
> 
> export graphDir=/p/projetos/monan_das/ss/mpas-bundle_3.0.2/mpas-jedi/graphics
> 
> export cdir=$PWD
> 
> export firstDate=2018041500
> export lastDate=2018041700
> export vDate=$firstDate
> 
> while [[ "$vDate" -le "$lastDate" ]]; do
>   for exp in Exp1 Exp2; do
>     daDiagDir="${cdir}/${exp}/CyclingDA/${vDate}"
>     WorkDir="${cdir}/${exp}/CyclingDA/${vDate}/stats"
>     mkdir -p "${WorkDir}"
>     cd "${WorkDir}" || exit 1
>     ln -fs "${graphDir}"/*.py ./
>     mainScript="DiagnoseObsStatistics.py"
>     NUMPROC=$(wc -l < "$PBS_NODEFILE")
>     python "${mainScript}" \
>       -n "${NUMPROC}" \
>       -p "${daDiagDir}" \
>       -o obsout \
>       -app variational \
>       -nout 1 \
>       > diags.log 2>&1
>     status=$?
>     if ! grep -q "Finished __main__ successfully" diags.log || [[ $status -ne 0 ]]; then
>       echo "ERROR in $0 : ${mainScript} failed" > FAIL
>       exit 1
>     fi
>   done
>   vDate=$(python "${cdir}/advanceCYMDH.py" "${vDate}" 6)
> done
> 
> exit 0
> ```

> [!Note]
> Fazer as adaptações necessárias para o seu usuário.

```
qsub generate_stats_omboma.sh
``` 

Plotagem dos resultados:

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/omboma_from2experiments

cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cd /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics

diff analyze_config.py /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/analyze_config.py

mv analyze_config.py analyze_config.py_default

cp /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/analyze_config.py .
```

> [!Warning]
> No script `analyze_config.py`, substitua a linha:
> 
> ```
> dbConf['expDirectory'] = os.getenv('EXP_DIR','/glade/derecho/scratch/'+user+'/mpas_jedi_tutorial/omboma_from2experiments')
>```
> 
> por:
> 
> ```
> dbConf['expDirectory'] = os.getenv('EXP_DIR','/p/projetos/monan_das/'+user+'/SPACK/eder/mpas_jedi_tutorial-v3.0.2/omboma_from2experiments')
> ```

> [!Note]
> Fazer as adaptações necessárias para o seu usuário.

```
cp SpawnAnalyzeStats.py SpawnAnalyzeStats.py_default
```

> [!Warning]
> Nesta etapa, utilizar o seguinte script `SpawnAnalyzeStats.py`:
> ```
> #!/usr/bin/env python3
> 
> from SpawnAnalyzeStatsArgs import args
> 
> import argparse
> import config as conf
> from predefined_configs import outerIter
> from copy import deepcopy
> import JobScript as js
> import os
> from pathlib import Path
> import re
> import textwrap
> 
> import AnalyzeStats as mainScript
> from analyze_config import analysisTypes
> 
> from analysis.AnalysisBase import anWorkingDir
> 
> jobenv = 'bash'
> jobbody = ['''
> date
> 
> export HDF5_DISABLE_VERSION_CHECK=1
> export NUMEXPR_MAX_THREADS=1
> 
> export pySourceDir="/p/projetos/monan_das/carlos.bastarz/SPACK/eder/mpas_jedi_tutorial-v3.0.2/omboma_from2experiments/graphics"
> 
> mainScript="AnalyzeStats"
> ln -sf "${pySourceDir}/${mainScript}.py" ./
> 
> module purge
> 
> export PYTHONDONTWRITEBYTECODE=1    
> 
> module list
> 
> success=1
> try=0
> 
> while [[ $success -ne 0 && $try -lt 5 ]]; do
>   ((try++))
>   echo "try=$try"
> 
>   python "${mainScript}.py" \
>     -n 1 \
>     -r 128 \
>     -d gnssrobndropp1d \
>     -app variational \
>     -nout 1 \
>     -a CYAxisExpLines \
>     > an.log 2>&1
> 
>   if grep -q 'TypeError: super() takes at least 1 argument (0 given)' an.log; then
>     sleep 2
>     source /home2/carlos.bastarz/.conda/envs/npl/bin/activate
>     module list
>   else
>     success=0
>   fi
> done
> 
> if ! grep -q 'Finished main() successfully' an.log; then
>   touch FAIL
>   exit 1
> fi
> 
> rm -f ./*.py
> 
> date
> 
> exit 0''']
> 
> def main():
>   '''
>   Main function that sequentially
>   () collates command-line agruments (SpawnAnalyzeStatsArgs) and static
>     configuration module (config)
>   () loops over selected DiagSpaces, and for each
>     - spawns a job that executes AnalyzeStats on multiple processors
>   '''
>   DiagSpaceConfig = deepcopy(conf.DiagSpaceConfig)
>   for key in sorted(DiagSpaceConfig):
>     if not DiagSpaceConfig[key]['process']: del DiagSpaceConfig[key]
> 
>   selectDiagSpaces = None
>   if args.diagSpaces:
>     selectDiagSpaces = str(args.diagSpaces).split(',')
> 
>   for key in sorted(DiagSpaceConfig):
>     if selectDiagSpaces is not None:
>       match = False
>       for space in selectDiagSpaces:
>         if space in key: match = True
>       if not match: del DiagSpaceConfig[key]
> 
>   if args.scriptdir:
>     scriptDir = Path(args.scriptdir)
>   else:
>     scriptDir = Path(os.getcwd())
> 
>   jobConf = {}
> 
>   if args.account: jobConf['account'] = args.account
>   if args.queue: jobConf['queue'] = args.queue
>   if args.memory: jobConf['memory'] = args.memory
>   jobConf['env'] = jobenv
>   for DiagSpace, dsConf in DiagSpaceConfig.items():
>     for analysisType in analysisTypes:
>       myJobConf = deepcopy(jobConf)
>       anGroup = dsConf['anGrp']
>       grpAtt = conf.anGroupConfig[anGroup]
>       npwork = grpAtt['npwork']
>       myJobConf['nnode'] = npwork
>       npread = grpAtt['npread']
>       myJobConf['nppernode'] = max(npwork, npread)
>       myJobConf['walltime'] = grpAtt['analyze walltime']
>       myJobConf['name'] = 'AnStat_'+DiagSpace+'_'+analysisType
>       myJobConf['filename'] = 'AnStat_'+DiagSpace
>       myJobConf['path'] = './'+anWorkingDir(DiagSpace, analysisType)
>       myJobConf['script'] = []
>       substitutions = {
>         'DIAGSPACE': DiagSpace,
>         'ANALYSISTYPE': analysisType,
>         'PYSOURCE': str(scriptDir),
>         'NPWORK': str(npwork),
>         'NPREAD': str(npread),
>         'JEDIAPP': args.jediAppName,
>         'NOUTER': str(args.nOuterIter),
>       }
>       for line in jobbody:
>         newline = line
>         for key, val in substitutions.items():
>           newline = re.sub(key, val, newline)
>         myJobConf['script'] += [newline+'\n']
>       job = js.JobScriptFactory(myJobConf)
>       job.create()
>       job.submit()
> if __name__ == '__main__': main()
> ```

```
source /home2/carlos.bastarz/.conda/envs/npl/bin/activate

./SpawnAnalyzeStats.py -a UMMM0014 -app variational -nout 1 -d gnssrobndropp1d
./SpawnAnalyzeStats.py -a UMMM0014 -app variational -nout 1 -d amsua_n18

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
``` 

Exemplo de saída:

```
display gnssrobndropp1d_analyses/CYAxisExpLines/omm/QCflag_good_TSeries_0min_gnssrobndropp1d_omm_RMS.pdf
```

<img width="681" height="549" alt="Image" src="https://github.com/user-attachments/assets/2e8629d0-63dc-4045-a626-e61f69575709" />