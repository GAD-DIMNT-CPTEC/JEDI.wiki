## Download testdata

> [!Warning]
> Ao longo do tutorial, utilize o host `ian05` para evitar problemas na execução dos scripts em Python na Jaci.

```
cd /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR

mkdir tutorial_202509NCAR
cd tutorial_202509NCAR

wget https://www2.mmm.ucar.edu/projects/mpas-jedi/tutorial/202509NCAR/testdata/mpasjedi_tutorial202509NCAR.tar.gz

wget -r -np -nH --cut-dirs=6 -R "index.html*" https://www2.mmm.ucar.edu/projects/mpas-jedi/tutorial/202509NCAR/testdata/sampleData/
```
> [!Note]
> Estes dados já se encontram baixados e disponíveis para uso a partir de:
> * /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR
> * /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/testdata

## Diretório de trabalho do tutorial

```
mkdir mpas_jedi_tutorial
cd mpas_jedi_tutorial
```

## Carregar ambientes

Carregar o ambiente de programação GNU:

```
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
```