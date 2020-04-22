# Pré-requisitos:
Para realizar a instalação do modelo meteorológico WRF, é necessário que alguns programas já estejam instalados.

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
Para instalar o mpich, baixe o arquivo utilize o link abaixo.
* wget http://www.mpich.org/static/downloads/3.3.2/mpich-3.3.2.tar.gz

Veja que o mpich3 será instalado no diretório /opt/mpich3/intel/3.3.2,  (esse diretório é apenas uma sugestão).
* No diretório onde está o mpich-3.3.2.tar.gz execute a seguinte sequência de comandos:
  1. tar xzvf mpich-3.3.2.tar.gz
  2. cd mpich-3.3.2
  3. ./configure --prefix=/opt/mpich3/intel/3.3.2
  4. make -j6
  5. make -j6 install
  6. cd ..

## NetCdf-4.1.3 ou superior
Para instalar o NetCdf-4.1.3 ou superior, baixe o arquivo em XXXXXX
instale no diretório XXXX/XXXX/XXXXXX, usando o comando XXXXX

## jasper-1.900.1
Para instalar o jasper-1.900.1, baixe o arquivo em XXXXXX
instale no diretório XXXX/XXXX/XXXXXX, usando o comando XXXXX

## libpng-1.2.50
Para instalar o libpng-1.2.50, baixe o arquivo em XXXXXX
instale no diretório XXXX/XXXX/XXXXXX, usando o comando XXXXX

## zlib-1.2.7 ou superior
Para instalar o zlib-1.2.7, baixe o arquivo em XXXXXX
instale no diretório XXXX/XXXX/XXXXXX, usando o comando XXXXX

# Baixando os arquivos do WRF
Baixe os aquivos em...
