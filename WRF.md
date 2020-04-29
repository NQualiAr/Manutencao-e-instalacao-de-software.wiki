# Pré-requisitos:
Para realizar a instalação do modelo meteorológico WRF, é necessário que alguns programas já estejam instalados.
* mpich
* Jasper
* libpng
* zlib
* HDF5 (opcional, porém pode ser utilizado por outros programas)
* NetCDF

***

`No caso dessa instalação, iremos utilizar o compilador intel. Todavia, pode-se escolher qualquer outro. Mas algumas modificações na descrição do compilador devem ser alteradas!`
***

## Compilador de fortran, C e C++
Para instalar o compilador fortran, C e C++:
  * obtenha o arquivo em: https://software.intel.com/en-us/parallel-studio-xe/choose-download 
      * `lembre-se que é necessário um e-mail institucional para ter acesso a esse arquivo !!!`
  * Descompacte o arquivo tar -xvf parallel_studio_xe_2020_cluster_edition.tgz
      * instale no diretório /opt/intel, usando o comando ./install.sh e siga as instruções

## Como muitas das bibliotecas a seguir irão necessitar dessas diretrizes, execute as linhas abaixo antes de continuar a instalação:

* export CC=icc
* export CXX=icpc
* export FC=ifort
* export F77=ifort
* export F90=ifort
* export CPP='icc -E'
* export CXXCPP='icpc -E'
* export CFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export CXXFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export FFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export FCFLAGS='-m64'


## mpich-3.0.1 ou superior
Para instalar o _**mpich3**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**mpich3**_ será instalado no diretório /opt/mpich3/intel/3.3.2,  (esse diretório é apenas uma sugestão).

  * wget http://www.mpich.org/static/downloads/3.3.2/mpich-3.3.2.tar.gz
  * No diretório onde está o mpich-3.3.2.tar.gz execute a seguinte sequência de comandos:
  1. tar xzvf mpich-3.3.2.tar.gz
  2. cd mpich-3.3.2
  3. ./configure --prefix=/opt/mpich3/intel/3.3.2
  4. make -j6  (j6 ===> o 6 indica o número de processadores que serão utilizados na compilação, depende de cada máquina)
  5. make -j6 install
  6. cd ..

## jasper-1.900.1
Para instalar o _**Jasper**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**Jasper**_ será instalado no diretório /usr/local/NETCDF/jasper/intel/1.900.1,  (esse diretório é apenas uma sugestão).
   * wget http://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/jasper-1.900.1.tar.gz
   * No diretório onde está o jasper-1.900.1.tar.gz execute a seguinte sequência de comandos:
   1. tar xzvf jasper-1.900.1.tar.gz
   2. cd jasper-1.900.1
   3. ./configure --prefix=/usr/local/NETCDF/jasper/intel/1.900.1
   4. make -j6
   5. make -j6 install
   6. cd ..

## libpng-1.2.50 ou superior
Para instalar o _**libpng**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**libpng**_ será instalado no diretório /usr/local/NETCDF/libpng/intel/1.6.37,  (esse diretório é apenas uma sugestão).
   * wget http://sourceforge.net/projects/libpng/files/libpng16/1.6.37/libpng-1.6.37.tar.gz/download
   * No diretório onde está o libpng-1.6.37.tar.gz execute a seguinte sequência de comandos:
   1. tar xzvf libpng-1.6.37.tar.gz
   2. cd libpng-1.6.37
   3. ./configure --prefix=/usr/local/NETCDF/libpng/intel/1.6.37
   4. make -j6
   5. make -j6 install
   6. cd ..

## zlib-1.2.7 ou superior
Para instalar o _**zlib**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**zlib**_ será instalado no diretório /usr/local/NETCDF/zlib/intel/1.2.11,  (esse diretório é apenas uma sugestão).
   * wget https://www.zlib.net/fossils/zlib-1.2.11.tar.gz
   * No diretório onde está o zlib-1.2.11.tar.gz execute a seguinte sequência de comandos:
   1. tar xzvf zlib-1.2.11.tar.gz
   2. cd zlib-1.2.11
   3. ./configure --prefix=/usr/local/NETCDF/zlib/intel/1.2.11
   4. make -j6
   5. make -j6 install
   6. cd ..

### O _**HDF5**_ é uma bibliotecas complementar e pode ser utilizado por outros modelos. Fica a sugestão de realizar sua instalação antes do NetCdf.

Para instalar o _**HDF5**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**HDF5**_ será instalado no diretório /usr/local/NETCDF/zlib/intel/1.2.11,  (esse diretório é apenas uma sugestão).
   * wget  https://support.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.10.5.tar.gz
   * No diretório onde está o hdf5-1.10.5.tar.gz execute a seguinte sequência de comandos:
   1. tar xzvf hdf5-1.10.5.tar.gz
   2. cd hdf5-1.10.5
   3. ./configure --prefix=/usr/local/NETCDF/hdf5/intel/1.10.5 --with-zlib=/usr/local/NETCDF/zlib/intel/1.2.11 --enable-unsupported --enable-static --enable-threadsafe --enable-fortran --enable-cxx
   4. make -j6
   5. make -j6 install
   6. cd ..
   
## Netcdf-4.1.3 
Veja que o _**NetCDF**_ será instalado no diretório /usr/local/NETCDF/netcdf/intel/4.1.3,  (esse diretório é apenas uma sugestão).
   1. git clone  https://github.com/erdc/netCDF.git netcdf-4.1.3
      * para ter certeza da versão baixada, olhar o arquivo "README.md" dentro da pasta de instalação. 
   2. cd netcdf-4.1.3
   3. ./configure --/usr/local/NETCDF/netcdf/intel/4.1.3 --enable-static --disable-netcdf-4 --disable-shared --disable-dap
   4. make -j6
   5. make check
   6. make -j6 install
   7. cd ..
***

# WRF - Aquisição dos arquivos de instalação:

* Uma vez que os pré-requisitos estão instalados, é possível inicializar a instalação do WRF.
* Seus arquivos para instalação podem ser obtidos no link abaixo:
   - https://www2.mmm.ucar.edu/wrf/users/download/get_source.html
   - caso não tenha um cadastro como usuário, acesse "New Users" e faça o seu, se já possui clique em "Returning Users".

Existem duas formas de obter o WRF.
1.  "Clonagem" do código direto do repositório público dos mantenedores do WRF:      
* WRF (código fonte) - inclui (WRF, WRFDA e o WRF-Chem)  `git clone https://github.com/wrf-model/WRF`
* WPS (pré-processador do WRF)   `git clone https://github.com/wrf-model/WPS`

2. Aquisição do código fonte sem pré-compilação. Nesse caso é necessária a descompactação e compilação dos módulos do WRF.
* https://github.com/wrf-model/WRF/releases/tag/v4.2
* https://github.com/wrf-model/WPS/releases/tag/v4.2
  * no final de cada página existem os arquivos fonte nos formatos zip e tar.gz, Windows e Linux, respectivamente.

# WRF - Compilação:
Nessa parte será feita a compilação utilizando o modo clássico.
1- acesse a pasta no qual o WRF será instalado e extraia o arquivo. `tar -xvf wrf.tar.gz` 
2- cd wrf
3- ./configure
   * Nessa parte você deve escolher o compilador (nosso caso intel) e também escolher entre os três tipos de paralelismo disponíveis no código (smpar, dmpar ou dm+sm). Normalmente escolhe-se dmpar. Uma breve pesquisa na internet pode mostrar a diferença entre cada modo e o que melhor se encaixe na sua utilização.
   * Feito sua escolha, temos que compilar o WRF.
4- ./compile em_real >> real.log (isso irá compilar o WRF e criar um arquivo com o log da instalação)
   * após o término, verifique na pasta "main" se foram gerados os arquivos: wrf.exe, real.exe, ndown.exe e tc.exe

# WPS - Compilação:
Nessa parte será feita a compilação utilizando o modo clássico.
1- acesse a pasta no qual o WPS será instalado e extraia o arquivo. `tar -xvf wps.tar.gz` 
2- cd wps
   * certifique-se que as variáveis do JASPER foram setadas corretamente no .bashrc ou .bash_profile.
   * caso esteja utilizando o BASH: 
        * export JASPERLIB=/usr/local/NETCDF/jasper/intel/1.900.1/lib
        * export JASPERINC=/usr/local/NETCDF/jasper/intel/1.900.1/include
   
   * caso esteja utilizando cshel:
        * setenv JASPERLIB /usr/local/NETCDF/jasper/intel/1.900.1/lib
        * setenv JASPERINC /usr/local/NETCDF/jasper/intel/1.900.1/include
3- ./configure
   * verifique no arquivo configure.wrf se tem a linha com o diretório do WRF
        * WRF_DIR= seu caminho para o wrf. Normalmente usa-se assim: WRF_DIR=../WRF

4- ./compile >> log.compile

    * verifique se os arquivos executáveis nas pastas:
        * geogrid.exe -> ls geogrid/*.exe e deverá aparecer o arquivo geogrid.exe
        * ungrib.exe ->  ls ungrib/*.exe  e deverá aparecer o arquivo ungrib.exe
        * metgrid.exe -> ls metgrid/*.exe e deverá aparecer o arquivo metgrid.exe

# WRF - Aquisição dos dados geográficos:
* Por padrão o WRF utiliza dados disponibilizados em sua página: 
 `https://www2.mmm.ucar.edu/wrf/users/download/get_sources_wps_geog.html`
 * clique em "Download Highest Resolution of each Mandatory Field"
 * descompacte o arquivo tar -xvf geog_high_res_mandatory.tar.gz 
 * Por padrão, renomeia-se o diretório criado para WPS_GEOG, mas não é necessário. Lembre-se de colocar o nome correto na variável "geog_data_path" no arquivo namelist.wps.