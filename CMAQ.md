# Pré-requisitos:
Para o funcionamento do modelo fotoquímico CMAQ, fazem-se necessários os programas.
* I/O API (ioapi)
* MCIP
* SMOKE

***
`No caso dessa instalação, estamos utilizando o compilador intel. Todavia, pode-se escolher qualquer outro. Mas algumas modificações na descrição do compilador devem ser alteradas!`
***

## I/O API v3.2
Para instalar o _**ioapi-3.2**_, baixe o arquivo utilizando o link abaixo.

Veja que o _**ioapi-3.2**_ será instalado no diretório /export/apps/models/ioapi/3.2,  (esse diretório é apenas uma sugestão).

  * git clone https://github.com/cjcoats/ioapi-3.2.git /export/apps/models/ioapi/3.2
  * No diretório onde está o ioapi-3.2 edite as seguintes linhas do arquivo Makefile:
       * Antes de editá-lo faça uma cópia: `cp -fr Makefile.template Makefile`
       * vi Makefile  
       **** EDITAR AS LINHAS ****
       * BIN= Linux2_x86_64               colocar     BIN= Linux2_x86_64ifort
       * NSTALL= ${HOME}                  colocar     INSTALL= ${BASEDIR}
       * NCFLIBS= -lnetcdff -lnetcdf      colocar     NCFLIBS= -L${NETCDF}/lib -lnetcdff -lnetcdf                                                                -L/usr/local/NETCDF/hdf5/intel/1.10.5/lib -lhdf5 -L/usr/local/NETCDF/zlib/intel/1.2.11/lib -lz                                               -L/usr/local/NETCDF/szip/intel/2.1.1/lib -lsz
       * make configure


