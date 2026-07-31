## obs2ioda

Clonar o repositorio do `obs2ioda` e compilar:

```
git clone -b release/1.0.0 https://github.com/NCAR/obs2ioda
cd obs2ioda/
mkdir build
cd build/
cmake ../ -DNCEP_BUFR_LIB=/p/projetos/monan_das/ss/env/spack-stack/spack-stack-inpe-test-release-2.1-gcc12/install/gcc/12.3.0/bufr-12.1.0-y5gjj7m/lib64/libbufr_4.so -DCMAKE_BUILD_TYPE=Release
make
ctest
```

Preparaçao dos dados:

```
cd ../../
mkdir -p obs_ioda/2018041500
cd obs_ioda/2018041500
```

```
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/obs_bufr/2018041500/prepbufr.gdas.20180415.t00z.nr.48h .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/obs_bufr/2018041500/gdas.1bamua.t00z.20180415.bufr .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/obs_bufr/2018041500/gdas.gpsro.t00z.20180415.bufr .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/obs_bufr/2018041500/gdas.satwnd.t00z.20180415.bufr .

ln -s ../../obs2ioda/build/bin/obs2ioda_v3 .
ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/obs_bufr/2018041500/obs_errtable .
```

Execução:

```
./obs2ioda_v3 prepbufr.gdas.20180415.t00z.nr.48h
./obs2ioda_v3 gdas.satwnd.t00z.20180415.bufr
./obs2ioda_v3 gdas.gpsro.t00z.20180415.bufr
./obs2ioda_v3 gdas.1bamua.t00z.20180415.bufr
```

Plotagem dos resultados:

```
cp -r /p/projetos/monan_das/carlos.bastarz/mpas_jedi_tutorial_202408_build-jedi_rel-develop/mpasbundlev3_local/code/mpas-jedi/graphics .

cd graphics/standalone

#ln -s /p/projetos/monan_das/carlos.bastarz/SPACK/jgerd/tutorial_202509NCAR/mpasjedi_tutorial202509NCAR/MPAS_JEDI_yamls_scripts/plot_obs_loc_tut.py .

source /home2/carlos.bastarz/.conda/envs/npl/bin/activate

sed -i "s,analyzed channel,analyzed channels,g" plot_obs_loc_tut.py

python plot_obs_loc_tut.py

source /home2/carlos.bastarz/.conda/envs/npl/bin/deactivate
```

> [!Note]
> Exemplo de saída:
>
>```
>display distri_airTemperature_aircraft_obs_2018041500_all.png
>```
><img width="1438" height="909" alt="Image" src="https://github.com/user-attachments/assets/955c056b-7add-4769-9517-015186b63da5" />