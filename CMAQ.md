# Pré-requisitos:
Para o funcionamento do modelo fotoquímico CMAQ, fazem-se necessários os programas.
* I/O API (ioapi)
* MCIP
* SMOKE

***
`No caso dessa instalação, estamos utilizando o compilador intel. Todavia, pode-se escolher qualquer outro. Mas algumas modificações na descrição do compilador devem ser alteradas!`
***



Em "src/Makefile"
        Alterar os valores das variáveis abaixo
                NETCDF     = /usr/local/NETCDF/netcdf/intel/4.1.3 (não é obrigatório o uso desse diretório ... 
                IOAPI_ROOT = /export/apps/models/ioapi/3.2        (escolha o que melhor se adeque ao seu sistema)
        Comentar
                #PVM = /usr/local/pvm3
        Retirar
                parâmetro "-lnetcdff"
                parâmetro "-L$(PVM)/lib -lpvm3 \"
        Acrescentar na variável FFLAGS a opção -openmp
                FFLAGS  = -openmp -FR -O3 -traceback -I$(NETCDF)/include -I$(IOAPI_ROOT)/Linux2_x86_64ifort

Em "src/"
        # make >> mcip-log.txt

    