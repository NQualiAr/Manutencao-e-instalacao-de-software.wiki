# Pré-requisitos:
Para o funcionamento do modelo fotoquímico CMAQ, fazem-se necessários os programas.
* NetCDF versão mais atualizada
* I/O API (ioapi)
* SMOKE (em construção, julho 2020)
* CMAQ

***
`No caso dessa instalação, estamos utilizando o compilador intel. Todavia, pode-se escolher qualquer outro. Mas algumas modificações na descrição do compilador devem ser alteradas!`
***

## NETCDF C-4.7.4 e F-4.5.3
**OBSERVAÇÃO**
Para a versão do _**CMAQ v5.3.1**_ é necessária a instalação do __**NETCDF**__ acima da versão 4.2. <br>
Esta versão possui os módulos de "C" e "fortran" separados. O CMAQ também necessita de uma instalação básica do netcdf. Sendo assim, decidimos manter as duas versões, pois o WRF necessita da instalação de bibliotecas adicionais, como por exemplo e HDF-5. Contudo, testes para verificar o funcionamento do WRF com a instalação básica do NETCDF em sua versão mais atualizada serão feitos.

1. Baixar a versão do "C": wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-c-4.7.4.tar.gz /hd1/cluster_nqualiar
2. Baixar a versão do "fortran": wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-fortran-4.5.3.tar.gz /hd1/cluster_nqualiar
3. Descompactar os dois arquivos: 
* cd /hd1/cluster_nqualiar <br>
* tar -xzvf netcdf-c-4.7.4.tar.gz
* tar -xzvf netcdf-fortran-4.5.2.tar.gz
4. Acesse a pasta: netcdf-c-4.7.4/ 
* export NFDIR=/usr/local/deps/intel/netcdf-4
5. Execute o comando: `./configure --prefix=${NFDIR} --disable-netcdf-4 --disable-dap --enable-static --enable-shared`
6. make check install
*
7. Para a compilação do netcdf-fortan, é preciso que o "include" do netcdf-c esteja no /etc/profile: <br>
`LD_LIBRARY_PATH={NFDIR}/lib:${NFDIR}/include:$LD_LIBRARY_PATH` <br>
* Para instalação do **netcdf fortran** devem ser exportadas as _flags_ abaixo antes de realizar a configuração. Também não é necessário passar os outros parâmetros de configuração, somente o local de instalação. <br>
7. Acesse a pasta:  netcdf-fortran-4.5.2/ 
8. Execute o comando: `CPPFLAGS=-I${NFDIR}/include LDFLAGS=-L${NFDIR}/netcdf-c-4.7.4/lib ./configure --prefix=${NFDIR}` 
9. make check install
`**Foram compilados no "**C**" as bibliotecas estáticas e dinâmicas (--enable-static --enable-shared) e no "**fortran**" isso não é necessário.**`

**Para testar se a instalação está correta digite:**
* para o netcdf fortran: `__nf-config --version__` <br>
* deve dar essa resposta:  _**netCDF-Fortran 4.5.3**_<br>
*
* para o netcdf C: `__nc-config --version__`<br>
* deve dar essa resposta:  _**netCDF 4.7.4**_<br>



## I/O API v3.2
Para instalar o _**ioapi-3.2**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**ioapi-3.2**_ será instalado no diretório /export/apps/models/IOAPI/3.2,  (esse diretório é apenas uma sugestão).

  * git clone https://github.com/cjcoats/ioapi-3.2.git /export/apps/models/IOAPI/3.2
  * Primeiro: no próprio diretório onde está o ioapi-3.2 é necessário editar o Makefile. 
       * Antes de editá-lo faça uma cópia: `cp -fr Makefile.template Makefile`
       * vi Makefile  
       **** EDITAR AS LINHAS ****
       * BIN= Linux2_x86_64               colocar     BIN= Linux2_x86_64ifort
       * BASEDIR=${pwd}                   colocar     BASEDIR= seu diretorio onde quer instalar o ioapi
       * INSTALL= ${HOME}                 colocar     INSTALL= ${BASEDIR}
       * CPLMODE    =                     colocar     CPLMODE    = nocpl
       * NCFLIBS= -lnetcdff -lnetcdf      colocar     NCFLIBS    = -L/usr/local/deps/netcdf/intel/netcdf-fortran-4.5.2/lib -lnetcdff  \
                                                                   -L/usr/local/deps/netcdf/intel/netcdf-c-4.7.4/lib -lnetcdf \
                                                                   -L/usr/local/deps/hdf5/intel/1.10.5/lib -lhdf5\
                                                                   -L/usr/local/deps/zlib/intel/1.2.11/lib -lz\
                                                                   -L/usr/local/deps/szip/intel/2.1.1/lib -lsz


    * Segundo: no diretório ioapi é necessário editar dois arquivos: `cd ioapi/`.
       * Antes de editá-lo faça uma cópia: `cp Makeinclude.Linux2_x86_64ifort Makeinclude.Linux2_x86_64ifort-old`,pois, utilizamos o ifort.
       * No arquivo Makeinclude.Linux2_x86_64ifort, editar as linhas abaixo, retirando os "#" comentários das duas primeiras e adicionando "#" como 
         comentário as duas últimas. Deixando-as como a sequência abaixo: 
           1. #OMPFLAGS  = -openmp      # for Intel compilers, version 15 or earlier
           2. #OMPLIBS   = -openmp
           3. OMPFLAGS  = -qopenmp
           4. OMPLIBS   = -qopenmp 
       * Em ARCHFLAGS...
       * Acrescentar a linha: `-DIOAPI_NCF4=1`
  **OBSERVAÇÃO**
*  A LINHA `-DIOAPI_NCF4=1` requer bibliotecas netCDF-4 ativadas para HDF, em vez de netCDF-3 PARA TODOS OS MAKEFILES. Para isso é necessário que as bibliotecas netCDF sejam criadas utilizando a flag `--disable-netcdf-4` <br>

       * Nessa mesma pasta, é necessário editar o arquivo "Makefile.nocpl".
       * Antes de editá-lo faça uma cópia: `cp Makefile.nocpl Makefile`.
       * Edite a linha BASEDIR = /export/apps/models/IOAPI/3.2  "mude de acordo com sua instalação"

  * Terceiro: no diretório "m3tools" (`cd m3tools/`) é necessário editar arquivo "Makefile.nocpl"
       * Antes de editá-lo faça uma cópia: `cp Makefile.nocpl Makefile`.
       * Edite a linha BASEDIR = /export/apps/models/IOAPI/3.2 colocando o mesmo diretório do arquivo
       

  * crie o diretório ${BIN} e faça o link das bibliotecas do NETCDF: `mkdir ${BIN} ou make dirs`

     1. Acesse a pasta Linux2_x86_64ifort: ` cd Linux2_x86_64ifort`
     2. Faça os links abaixo:
        `ln -s /usr/local/deps/netcdf/intel/netcdf-c-4.7.4/lib/libnetcdf.* . `
        `ln -s /usr/local/deps/netcdf/intel/netcdf-fortran-4.5.2/lib/libnetcdff.* .`

* exportar a variavel BIN: `export BIN=Linux2_x86_64ifort`
* execute o comando: `make configure`
* execute o comando: `make all`
* copie os arquivos do diretório: ioapi/fixed_src para o /Linux2_x86_64ifort
   cp ioapi/fixed.src/* ../../Linux2_x86_64ifort

** Finalização:
Se o arquivo "libioapi.a" for criado dentro do diretório ${BIN}, ou seja, `/export/apps/models/IOAPI/3.2/Linux2_x86_64ifort/`, então a 
instalação foi concluída com êxito!




## SMOKE-V4.7 ou superior

Preste atenção neste detalhe que está escrito na página oficial do `https://www.cmascenter.org/download/software/smoke/smoke_4-7.cfm?DB=TRUE`

" ... NOTE: SMOKE will only work with variants of the UNIX C-shell (tcsh or csh). The scripts do not work with other shells such as bash..."

Veja que o _**SMOKE4.7**_ será instalado no diretório /export/apps/models/M3HOME/SMOKE/4.7,  (esse diretório é apenas uma sugestão).<br>

Para instalar o _**SMOKE4.7**_, baixe o arquivo utilizando os links abaixo.<br>
1. **SMOKE**
* git clone https://github.com/CEMPD/SMOKE.git  /export/apps/models/SMOKE/4.7 <br>
   Nesse comando será feito o download sempre da última versão lançada, verifique a versão antes de continuar a instalação

2. **Programas adicionais para resolver problemas conhecidos na instalação e funcionamento do SMOKE - Bug fixes **
Podem ser encontrados na página `https://github.com/CEMPD/SMOKE/releases/`<br>
* wget https://github.com/CEMPD/SMOKE/releases/download/SMOKEv47_Oct2019/smoke_install_v47.csh<br>
* wget https://github.com/CEMPD/SMOKE/releases/download/SMOKEv47_Oct2019/smoke_v47.nctox.data.tar.gz<br>
* wget https://github.com/CEMPD/SMOKE/releases/download/SMOKEv47_Oct2019/smoke_v47.Linux2_x86_64ifort.tar.gz<br>

Mova esses arquivos para o diretório do SMOKE ou realize o download direto do diretório.

export SMK_HOME=/export/apps/models/SMOKE/4.7
cd ${SMK_HOME}
source smoke_install_v47.csh
ls subsys/smoke/Linux2_x86_64ifort/ para verificar se os arquivos executáveis foram gerados


## CMAQ-5.3.1
Veja que o _**CMAQ-v5.3.1**_ será instalado no diretório /export/apps/models/M3HOME/CMAQ/5.3.1,  (esse diretório é apenas uma sugestão).<br>

1. Para instalar o _**CMAQ-v5.3.1**_, baixe o arquivo utilizando os links abaixo: .<br>
git clone -b master https://github.com/USEPA/CMAQ.git CMAQ_REPO

* Antes de começar a instalação, acesse a pasta CMAQ_REPO/CCTM/src/cio/ e apague o arquivo centralized_io_module.F
* Execute o comando abaixo para que uma nova versão dele seja baixada.
wget https://github.com/USEPA/CMAQ/tree/master/DOCS/Known_Issues/CMAQv5.3.1-i2/centralized_io_module.F
* Esse arquivo é a resolução de um problema encontrado por usuários do CMAQ. 

* Essa pasta CMAQ_REPO pode ficar em qualquer local no seu computador, no arquivo config_cmaq.csh o local de instalação do CMAQ pode ser alterado. Todavia, nossa sugestão é colocá-la no mesmo diretório de instalação do CMAQ !

2. Acesse a pasta CMAQ_REPO e execute o arquivo bldit_project.csh: `./bldit_project.csh intel` 

3. O arquvivo **config_cmaq.csh** estará disponível na pasta CMAQ_HOME, para que você edite as linhas necessárias. 
* Execute  o comando `vi config_cmaq.csh` ou utilize outro editor de texto.
* Edite as linhas abaixo, que ficam logo abaixo de **case intel**.     
  setenv CMAQ_HOME $cwd   coloque o seu diretório de instalação ==> exemplo: /export/apps/models/CMAQ/5.3.1     <br>
<br>
  #> I/O API, netCDF, and MPI library locations<br>
  setenv IOAPI_MOD_DIR   ioapi_mod_intel  ==> opt/IOAPI/3.2/Linux2_x86_64ifort #> I/O API precompiled modules    <br>
  setenv IOAPI_INCL_DIR  iopai_inc_intel  ==> opt/IOAPI/3.2/Linux2_x86_64ifort #> I/O API include header files   <br>
  setenv IOAPI_LIB_DIR   ioapi_lib_intel  ==> opt/IOAPI/3.2/Linux2_x86_64ifort #> I/O API libraries              <br>
  setenv NETCDF_LIB_DIR  netcdf_lib_intel ==> /usr/local/deps/netcdf/intel/4.1.3/lib                  #> netCDF directory path          <br>
  setenv NETCDF_INCL_DIR netcdf_inc_intel ==> /usr/local/deps/netcdf/intel/4.1.3/include              #> netCDF directory path          <br>
  setenv MPI_LIB_DIR     mpi_lib_intel    ==> /opt/openmpi                                            #> MPI directory path             <br>

```sh
 #> Compiler Aliases and Flags
        setenv myFC mpifort
        setenv myCC icc
        setenv myFSTD "-O3 -fno-alias -mp1 -fp-model source"
        setenv myDBG  "-O0 -g -check bounds -check uninit -fpe0 -fno-alias -ftrapuv -traceback"
        setenv myLINK_FLAG "-qopenmp"
        setenv myFFLAGS "-fixed -132"
        setenv myFRFLAGS "-free -O3 -xHost -qopenmp" 
        setenv myCFLAGS  "-O3 -xHost -qopenmp"   
        setenv extra_lib "-Wl,-rpath,/usr/local/deps/netcdf/intel/netcdf-fortran-4.5.2/lib -Wl,-rpath,/usr/local/deps/hdf5/intel/1.10.5/lib \
                           -L/usr/local/deps/hdf5/intel/1.10.5/lib -lhdf5_hl -lhdf5 -Wl,-rpath,/usr/local/deps/szip/intel/2.1.1/lib \
                           -L/usr/local/deps/szip/intel/2.1.1/lib -lsz -Wl,-rpath,/usr/local/deps/zlib/intel/1.2.11/lib \
                           -L/usr/local/deps/zlib/intel/1.2.11/lib -lz -lcurl" 

        setenv netcdff_lib "/usr/local/deps/netcdf/intel/netcdf-fortran-4.5.2/lib/libnetcdff.a"

```
* acrescente o seu compilador de MPI entre as aspas abaixo da linha **#> Compiler Aliases and Flags**
  setenv myFC mpifort # estava **mpiifort** verifique o nome do seu compilador de mpi, neste caso estava escrito errado <br>
  setenv mpi_lib " "        #> No Library specification needed for mpiifort  <br>
                            #> -lmpich for mvapich <br>
                            #> -lmpi for openmpi <br>
 [...]
        setenv myLINK_FLAG "-openmp"     trocar para   "-qopenmp"  <br>

Salve, saia do arquivo e execute o comando abaixo não esqueça de indicar o compilador, nesse caso "intel".  <br>

./config_cmaq.csh intel

* Dependendo do shellscript que você está utilizando, os comandos não irão funcionar. Eles são programados para serem executados em **c-shel**. Então execute o comando `csh` no seu prompt de comandos e execute o comando `./config_cmaq.csh intel` novamente
4. Acesse as pasta PREP/icon, PREP/bcon e PREP/mcip para compilar os arquivos executáveis.
    * PREP/icon    = editar o arquivo bldit_icon.csh (caso seja necessário) e execute: `./bldit_icon.csh intel`
    * PREP/bcon    = editar o arquivo bldit_bcon.csh (caso seja necessário) e execute: `./bldit_bcon.csh intel`
    * CCTM/scripts = editar o arquivo bldit_cctn.csh (caso seja necessário) e execute: `./bldit_cctm.csh intel`

* O pré-processador MCIP agora vem acoplado ao CMAQ. Sendo assim, você deve acessar a pasta     
    * PREP/mcip    = editar o arquivo Makefile       (caso seja necessário) e execute: `make`
* Edite as linhas abaixo:
```sh
NETCDF = /export/apps/models/CMAQ/5.3.1/lib/x86_64/intel/netcdf
IOAPI_ROOT = /opt/IOAPI/3.2
LIBS    = -L$(IOAPI_ROOT)/Linux2_x86_64ifort -lioapi \
          -L$(NETCDF)/lib -lnetcdff -lnetcdf -Wl,--unresolved-symbols=ignore-in-object-files
```
* Esta parte abaixo ainda não foi verificada
* Exports necessários para a compilação do CMAQ <br>
1. export extra_lib="-lpthread"<br>
2. export compiler=ifort<br>
3. export myFC=ifort<br>
4. export myCC=icc<br>
5. export myLINK_FLAG="-static-intel -qopenmp -lpthread"<br>
6. export myFFLAGS="-qopenmp -lpthread -fixed -132 -O3 -override-limits -fno-alias -mp1 -fp-model precise"<br>
7. export  myFRFLAGS="-free -O3 -fno-alias -fp-model precise -mp1"<br>
8. export  myCFLAGS="-O2"<br>

+++++ESTAMOS ATUALIZANDO AS INDICAÇÕES DAQUI PARA BAIXO. DESCULPE OS TRANSTORNOS (28/07/2020)
## MCIP
Para instalar o _**mcipv4.1**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**mcipv4.1**_ será instalado no diretório /export/apps/models/mcip/4.1,  (esse diretório é apenas uma sugestão).

Em "src/Makefile"
    * Alterar os diretórios das variáveis abaixo <br>
       1. NETCDF =/usr/local/deps/netcdf/intel/4.1.3  (não é obrigatório o uso desse diretório escolha o que melhor se adeque ao seu sistema) <br> 
       2. IOAPI_ROOT =/export/apps/models/ioapi/3.2      
    * Comentar<br>
       3. #PVM = /usr/local/pvm3<br>
    * Retirar<br>
       4. parâmetro "-lnetcdff"<br>
       5. parâmetro "-L$(PVM)/lib -lpvm3 \"<br>
    * Acrescentar na variável FFLAGS a opção -openmp<br>
       6. FFLAGS  = -openmp -FR -O3 -traceback -I$(NETCDF)/include -I$(IOAPI_ROOT)/Linux2_x86_64ifort<br>

Em "src/"<br>
        make >> mcip-log.txt<br>









     4	11:59	mkdir cmaq5.3
     6	11:59	setenv CMAQ_HOME /opt/apps_intel/cmaq/cmaq5.3/
    14	12:09	cd scripts/
    26	12:21	cd BLD_CCTM_v53_intel/
    31	12:26	source config_cmaq.csh inel
    34	12:27	./bldit_cctm.csh intel | & tee bld_cmaq5.3.log
    59	13:10	ln -sf ../ioapi/fixed_src/* .
    62	13:10	cd /opt/apps_intel/cmaq/
    64	13:11	cd cmaq5.3/
   106	13:17	cd CCTM/
   108	13:18	cd src/cio/
   111	13:18	rm centralized_io_module.F
   156	13:28	git clone -b master https://github.com/USEPA/CMAQ CMAQ_REPO
   158	13:29	cd CMAQ_REPO/CCTM/src/cio/

   
   172	13:33	pwd
   173	13:33	./bldit_project.csh
   178	13:35	echo $CMA_HOME
   179	13:35	echo $CMAQ_HOME
   181	13:35	source config_cmaq.csh intel
   
   187	13:40	rm -fr BLD_CCTM_v53_intel
   
   
   194	13:44	source ../../config_cmaq.csh intel
   197	13:47	rm -fr BLD_CCTM_v53_intel/
   198	13:48	cd ../..//
   200	13:48	cd CMAQ_REPO/
   202	13:48	cd CCTM/src/c
   203	13:48	cd CCTM/src/cio/
   205	13:48	cp -fr centralized_io_module.F_OLD centralized_io_module.F
   206	13:50	git clone DOCS/Known_Issues/CMAQv5.3-i2/centralized_io_module.F
   208	13:52	less centralized_io_module.F
   209	13:52	cd ../../
   213	13:52	cd ..
   215	13:52	cd CCTM/scripts/
   217	13:52	./bldit_cctm.csh intel | & tee build_cctm.log
   218	13:58	ls
   219	13:58	ls BLD_CCTM_v53_intel/








