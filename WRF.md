# Pré-requisitos:
Para realizar a instalação do modelo meteorológico WRF, é necessário que alguns programas já estejam instalados.
* mpich ou openmpi
* Jasper
* libpng
* zlib
* HDF5 
* NetCDF

***

`No caso dessa instalação, iremos utilizar o compilador intel. Todavia, pode-se escolher qualquer outro. Mas algumas modificações na descrição do compilador devem ser alteradas!`
***

## Compilador de fortran, C e C++
Para instalar o compilador fortran, C e C++:
  * obtenha o arquivo em: `https://software.intel.com/en-us/parallel-studio-xe/choose-download` 
      * `lembre-se que é necessário um e-mail institucional para ter acesso a esse arquivo !!!`
  * Descompacte o arquivo executando o comando: `tar -xvf parallel_studio_xe_2020_cluster_edition.tgz`
      * instale no diretório /opt/intel, usando o comando ./install.sh e siga as instruções

## Como muitas das bibliotecas a seguir irão necessitar dessas diretrizes, execute as linhas abaixo antes de continuar a instalação:

* export CC=icc
* export CXX=icpc
* export FC=ifort
* export F77=ifort
* export F90=ifort        `não usar essa linha quando for compilar o _**mpich-3**_`
* export CPP='icc -E'
* export CXXCPP='icpc -E'
* export CFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export CXXFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export FFLAGS='-O2 -xHost -ip -no-prec-div -static-intel'
* export FCFLAGS='-m64'


## mpich-3.0.1 ou superior
Para instalar o _**mpich3**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**mpich3**_ será instalado no diretório /opt/mpich3/intel/3.3.2,  (esse diretório é apenas uma sugestão).

  * `wget http://www.mpich.org/static/downloads/3.3.2/mpich-3.3.2.tar.gz`
  * No diretório onde está o mpich-3.3.2.tar.gz execute a seguinte sequência de comandos:
  1. tar xzvf mpich-3.3.2.tar.gz
  2. cd mpich-3.3.2
  3. ./configure --prefix=/opt/mpich3/intel/3.3.2
  4. make -j6  (j6 ===> o 6 indica o número de processadores que serão utilizados na compilação, depende de cada máquina)
  5. make -j6 install
  6. cd ..

## openmpi-4.0.4 ou superior
Para instalar o _**openmpi**_

Veja que o _**openmpi**_ será instalado no diretório /opt/openmpi/intel/4.0.4,  (esse diretório é apenas uma sugestão).
  * Você pode acessar a página oficial para baixar o arquivo nas versões em rpm, .bz2 e .tar.gz
  * `https://www.open-mpi.org/software/ompi/v4.0/` ou baixar o rpm na página `https://rpmfind.net/linux/rpm2html/search.php?query=openmpi`
  * **Nesse tutorial pegamos o arquivo na página oficial do openmpi e no formato .tar.gz**
  * `wget https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.4.tar.gz`
  * No diretório onde está o openmpi-4.0.4.tar.gz execute a seguinte sequência de comandos:
  1. tar xzvf openmpi-4.0.4.tar.gz
  2. cd openmpi-4.0.4
  3. ./configure --prefix=/opt/openmpi --enable-static 
  4. make -j6  (j6 ===> o 6 indica o número de processadores que serão utilizados na compilação, depende de cada máquina)
  5. make check
  6. make -j6 install
  7. Acrescentar a linha abaixo, no final do arquivo `/etc/ld.so.conf`<br>
      `/opt/intel/compilers_and_libraries_2020.1.217/linux/compiler/lib/intel64_lin`
  8. Atualizar as bibliotecas digitando no terminal: "ldconfig"
  8. cd ..

## jasper-1.900.1
Para instalar o _**Jasper**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**Jasper**_ será instalado no diretório /usr/local/NETCDF/jasper/intel/1.900.1, <br> (esse diretório é apenas uma sugestão).
   * `wget http://www2.mmm.ucar.edu/wrf/OnLineTutorial/compile_tutorial/tar_files/jasper-1.900.1.tar.gz`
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
   * `wget http://sourceforge.net/projects/libpng/files/libpng16/1.6.37/libpng-1.6.37.tar.gz/download`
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
   * `wget https://www.zlib.net/fossils/zlib-1.2.11.tar.gz`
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
   *` wget  https://support.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.10.5.tar.gz`
   * No diretório onde está o hdf5-1.10.5.tar.gz execute a seguinte sequência de comandos:
   1. tar xzvf hdf5-1.10.5.tar.gz
   2. cd hdf5-1.10.5
   3. ./configure --prefix=/usr/local/NETCDF/hdf5/intel/1.10.5 --with-zlib=/usr/local/NETCDF/zlib/intel/1.2.11 --enable-unsupported --enable-static --enable-threadsafe --enable-fortran --enable-cxx
   4. make -j6
   5. make -j6 install
   6. cd ..
   
## NETCDF C-4.7.4 e F-4.5.3

* OBSERVAÇÃO Para a versão do CMAQ v5.3.1 é necessária a instalação do NETCDF acima da versão 4.2.<br>
Esta versão possui os módulos de "C" e "fortran" separados. O CMAQ também necessita de uma instalação básica do netcdf. Sendo assim, decidimos manter as duas versões, pois o WRF necessita da instalação de bibliotecas adicionais, como por exemplo e HDF-5. Contudo, testes para verificar o funcionamento do WRF com a instalação básica do NETCDF em sua versão mais atualizada serão feitos.<br>

1. Baixar a versão do "C": `wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-c-4.7.4.tar.gz /hd1/cluster_nqualiar` <br>
2. Baixar a versão do "fortran": `wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-fortran-4.5.3.tar.gz /hd1/cluster_nqualiar` <br>
3. Descompactar os dois arquivos:  <br>
> cd /hd1/cluster_nqualiar        <br>
> tar -xzvf netcdf-c-4.7.4.tar.gz <br>
> tar -xzvf netcdf-fortran-4.5.2.tar.gz  <br>

4. Acesse a pasta: netcdf-c-4.7.4/        <br>
5. execute o comando ou ponha esta linha no "/etc/profile" 
> `export NFDIR=/usr/local/deps/netcdf/intel `  <br>

6. Execute o comando: `./configure --prefix=${NFDIR}/netcdf-c-4.7.4 --disable-netcdf-4 --disable-dap --enable-static --enable-shared` <br>
> make check install <br>

7. Para a compilação do netcdf-fortan, é preciso que o "**include**" do **netcdf-c** esteja no /etc/profile:  <br>
>  `LD_LIBRARY_PATH={NFDIR}/lib:${NFDIR}/include:$LD_LIBRARY_PATH`   <br>

8. Para instalação do **netcdf-fortran** devem ser exportadas as flags abaixo antes de realizar a configuração. Também não é necessário passar os outros parâmetros de configuração, somente o local de instalação. <br>

9. Acesse a pasta: netcdf-fortran-4.5.2/ <br>
> Execute o comando: `CPPFLAGS=-I${NFDIR}/netcdf-c-4.7.4/include LDFLAGS=-L${NFDIR}/netcdf-c-4.7.4/lib ./configure --prefix=${NFDIR}/netcdf-fortran-4.5.2` <br>
> make check install **Foram compilados no "netcdf-C" as bibliotecas estáticas e dinâmicas (--enable-static --enable-shared) e no "netcdf-fortran" isso não é necessário.** <br>
* Para verificar se o sistema está reconhecendo as bibliotecas do netcdf, digite os comandos abaixo: <br>

* para o netcdf fortran: `nf-config --version` <br>
> deve dar essa resposta: **netCDF-Fortran 4.5.3** <br>
* para o netcdf C: `nc-config --version` <br> 
> deve dar essa resposta: **netCDF 4.7.4**  <br>


## WRF - Aquisição dos arquivos de instalação:

* Uma vez que os pré-requisitos estão instalados, é possível inicializar a instalação do WRF.
* Seus arquivos para instalação podem ser obtidos no link abaixo:
   - https://www2.mmm.ucar.edu/wrf/users/download/get_source.html
   - caso não tenha um cadastro como usuário, acesse "New Users" e faça o seu, se já possui clique em "Returning Users".

Existem duas formas de obter o WRF.
1.  "Clonagem" dos diretórios direto do repositório público WRF (Neste não precisa descompactar os arquivos):      
* WRF (código fonte) - inclui (WRF, WRFDA e o WRF-Chem)  `git clone https://github.com/wrf-model/WRF.git`
* WPS (pré-processador do WRF)   `git clone https://github.com/wrf-model/WPS.git`


2. Aquisição do código fonte sem pré-compilação. Nesse caso é necessária a descompactação e compilação dos módulos do WRF.
* wget https://github.com/wrf-model/WRF/archive/v4.2.tar.gz   `ficará com o nome v4.2.tar.gz   => WRF`
* wget https://github.com/wrf-model/WPS/archive/v4.2.tar.gz   `ficará com o nome v4.2.tar.gz.1 => WPS`
Só uma questão de nomenclatura dos arquivos. Quando for descompactá-los, eles assumirão os nomes corretos !
**ou** acesse o site abaixo e procure no final de cada página existem os arquivos fonte nos formatos zip e tar.gz, Windows e Linux, respectivamente.

* https://github.com/wrf-model/WRF/releases/tag/v4.2
* https://github.com/wrf-model/WPS/releases/tag/v4.2 
  
**Existe ainda uma outra maneira:** 
Acesse o site de usuários do modelo: `https://www2.mmm.ucar.edu/wrf/users/download/get_sources.html#current`
Nesse caso a versão disponibilizada lá é a 4.0

# WRF - Compilação (Nessa parte será feita a compilação utilizando o modo clássico)

1. acesse a pasta no qual o WRF será instalado e extraia o arquivo. `tar -xvf wrf.tar.gz` 
2. cd wrf
3. ./configure
   * Nessa parte você deve escolher o compilador (nosso caso intel) e também escolher entre os três tipos de paralelismo disponíveis no código (smpar, dmpar ou dm+sm). Normalmente escolhe-se dmpar. Uma breve pesquisa na internet pode mostrar a diferença entre cada modo e o que melhor se encaixe na sua utilização.
   * Feito sua escolha, temos que compilar o WRF.
4. ./compile em_real >> real.log (isso irá compilar o WRF e criar um arquivo com o log da instalação)
   * após o término, verifique na pasta "main" se foram gerados os arquivos: wrf.exe, real.exe, ndown.exe e tc.exe

** em alguns casos pode ocorrer um erro na aquisição da variável JASPERLIB, mesmo com ela já configurada no "/etc/profile".
Para resolver esse problema, é só alterar a linha 223 do arquivo /diretorio_do_WRF/arch/Config.pl.

* Altere a variável de "FALSE" para "TRUE": `$I_really_want_to_output_grib2_from_WRF = "TRUE"`


# WPS - Compilação (Nessa parte será feita a compilação utilizando o modo clássico)

1. acesse a pasta no qual o WPS será instalado e extraia o arquivo. `tar -xvf wps.tar.gz` 
2. cd wps
   * certifique-se que as variáveis do JASPER foram setadas corretamente no .bashrc ou .bash_profile.
   * caso esteja utilizando o BASH: 
        * export JASPERLIB=/usr/local/NETCDF/jasper/intel/1.900.1/lib
        * export JASPERINC=/usr/local/NETCDF/jasper/intel/1.900.1/include
   
   * caso esteja utilizando cshel:
        * setenv JASPERLIB /usr/local/NETCDF/jasper/intel/1.900.1/lib
        * setenv JASPERINC /usr/local/NETCDF/jasper/intel/1.900.1/include
3. ./configure
   * verifique no arquivo configure.wrf se tem a linha com o diretório do WRF
        * WRF_DIR= seu caminho para o wrf. Normalmente usa-se assim: WRF_DIR=../WRF

4. ./compile >> log.compile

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

# WRF - Criação do diretório de simulação:
Por padrão, cada usuário deve ter acesso ao diretório de instalação do WRF para que possa executar os arquivos necessários. Todavia, essa forma de utilização pode trazer alguns problemas. Sendo assim, uma forma segura é criar links das pastas do WRF/WPS para cada um os usuários e assim elimina-se os problemas de acesso.

1. Cada usuário do WRF deverá criar uma pasta de utilização. Exemplo: mkdir /home/meunome/wrf
2. Fazer o link dos arquivos do WRF para esta pasta
   * cd /home/meunome/wrf
   * ln -sf /ondeestaoWRF/run/* . 
   * ln -sf /ondeestaoseuWPS/* .
   * Apague os arquivos namelist.input, namelist.wps e Vtable, pois como serão links, qualquer pessoa que os altere, irá alterar o seu também.
   * Agora faça uma cópia destes arquivos para sua pasta:
      1. cp /ondeestaseuWRF/run/namelist.input .
      2. cp /ondeestaseuWPS/namelist.wps .  
      3. cp /ondeestaseuWPS/ungrib/Variable_Tables/Vtable.??? esse arquivo depende do seu uso específico. Nesse caso utilizaremos o arquivo  **Vtable.GFS**. Feito isso, faça o link desse arquivo para a variável Vtable com o seguinte comando:  `ln -sf Vtable.GFS Vtable`.

# WRF - Simulação:

Com todos os arquivos no local certo, a execução do WRF e seu pré-processador se torna possível com os seguintes comandos:

* WPS
1. ./link_grib.csh /ondeestaoseusdadosmeteorologicos/GFS ou fnl
2. ./geogrid.exe
3. ./ungrib.exe
4. ./metgrid.exe

* WRF
1. mpirun -np 1 ./real.exe. O comando ./real.exe pode ser executado somente ele, pois roda somente em "serial"
   * -np 1 indica o número de processadores a serem utilizados nessa parte. 
   * Verifique o sucesso de sua rodada olhando o arquivo rsl.error.0000 com o comando: `tail rsl.error.0000`. Existem outras formas de olhar esse arquivo, esta apresentada é a mais básica.
   * Verifique se os arquivos "wrfbdy_d01" e "wrfinput_d*" foram criados. Caso afirmativo é só rodar o WRF com o comando:
2. mpirun -np 8 ./wrf.exe
   * -np 8 indica o número de processadores a serem utilizados. Aqui o processamento em paralelo do WRF pode ser utilizado. 
   * * Verifique o sucesso de sua rodada olhando o arquivo rsl.error.0000 com o comando: `tail rsl.error.0000`, deve aparecer a mensagem de SUCESSO, no final do arquivo e devem ser gerados os arquivos wrfout_d*.
                 