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
Para instalar o compilador fortran, C e C++, baixe o arquivo em XXXXXX
instale no diretório XXXX/XXXX/XXXXXX, usando o comando XXXXX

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
  4. make -j6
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


# WRF - Instalação:
