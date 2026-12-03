# Instalação do ORCA 6.1.1 com OpenMPI 4.1.8

Guia de referência para instalar e disponibilizar o ORCA 6.1.1 em um sistema Linux x86-64 com gerenciamento de módulos Tcl e OpenMPI compartilhado.

> **Escopo da validação:** o procedimento abaixo foi aplicado a uma distribuição pré-compilada do ORCA 6.1.1, vinculada ao OpenMPI 4.1.8. O carregamento do módulo e uma execução serial de um cálculo de água (H₂O) foram validados. A execução paralela com múltiplos processos MPI não faz parte desta validação.

## 1. Características da instalação

| Item | Valor |
|---|---|
| Aplicação | ORCA |
| Versão | 6.1.1 |
| Sistema | Linux x86-64 |
| Distribuição | Binários pré-compilados com OpenMPI compartilhado |
| MPI | OpenMPI 4.1.8 |
| Compilador associado ao MPI | GCC 13.2 |
| Gerenciador de ambiente | Environment Modules / módulos Tcl |

A versão do OpenMPI carregada deve corresponder àquela esperada pela distribuição compartilhada do ORCA. Neste procedimento foi utilizado OpenMPI 4.1.8 compilado com GCC 13.2.

## 2. Pré-requisitos

- Acesso administrativo para instalar os arquivos em um diretório compartilhado.
- Distribuição Linux x86-64 compatível com os binários do ORCA.
- Pacote pré-compilado do ORCA 6.1.1 para Linux x86-64 com OpenMPI compartilhado.
- OpenMPI 4.1.8 disponível no ambiente, compilado com GCC 13.2.
- Environment Modules ou Lmod com suporte a módulos Tcl.
- Diretórios de aplicação e de módulos definidos pelo administrador.

Os caminhos usados nos exemplos são ilustrativos. Substitua-os pelos diretórios adotados no sistema de destino.

## 3. Definição dos diretórios

Para manter os exemplos independentes de uma infraestrutura específica, considere:

- Diretório de instalação do ORCA: `/opt/apps/orca/6.1.1_shared_openmpi-4.1.8`
- Diretório do OpenMPI: `/opt/apps/openmpi/4.1.8_gcc-13.2`
- Arquivo do módulo: `/opt/modules/orca/6.1.1_shared_openmpi-4.1.8`
- Diretório temporário de trabalho: `/opt/build/orca`

Ajuste os caminhos conforme a política local de administração de software.

## 4. Verificação do OpenMPI

Carregue o módulo correspondente ao OpenMPI 4.1.8:

```bash
module purge
module load openmpi/gnu/4.1.8_gcc-13.2_cpu
```

Verifique o executável, a versão e a variável de ambiente:

```bash
which mpirun
mpirun --version
ompi_info --version
echo "$MPI_ROOT"
```

Confirme também a existência da biblioteca compartilhada `libmpi.so` no diretório `lib` da instalação do OpenMPI.

A versão observada durante a validação foi:

```text
Open MPI 4.1.8
```

## 5. Instalação dos arquivos do ORCA

Após disponibilizar e extrair o pacote em um diretório temporário, copie o conteúdo para o diretório definitivo.

Exemplo de cópia com `rsync`:

```bash
sudo rsync -avh --progress \
    /opt/build/orca/orca_6_1_1_linux_x86-64_shared_openmpi418/ \
    /opt/apps/orca/6.1.1_shared_openmpi-4.1.8/
```

Ajuste a propriedade dos arquivos para a conta administrativa responsável pela instalação. No procedimento de referência, os arquivos foram mantidos sob propriedade de `root:root`:

```bash
sudo chown -R root:root \
    /opt/apps/orca/6.1.1_shared_openmpi-4.1.8
```

Verifique o executável principal:

```bash
sudo ls -lh /opt/apps/orca/6.1.1_shared_openmpi-4.1.8/orca
```

Na instalação de referência, o executável principal tinha permissão `755` e a instalação ocupava aproximadamente 17 GB.

## 6. Criação do módulo Tcl

Crie o diretório de módulos, caso ainda não exista, e o arquivo:

`/opt/modules/orca/6.1.1_shared_openmpi-4.1.8`

Conteúdo:

```tcl
#%Module1.0#####################################################################

set APPPATH /opt/apps/orca/6.1.1_shared_openmpi-4.1.8

proc ModulesHelp { } {
    puts stderr "ORCA 6.1.1 (Pre-compiled binaries with OpenMPI 4.1.8)"
    puts stderr "Installation PATH: /opt/apps/orca/6.1.1_shared_openmpi-4.1.8"
    puts stderr "Requires OpenMPI 4.1.8 compiled with GCC 13.2"
}

module-whatis "ORCA 6.1.1 (Shared OpenMPI 4.1.8, GCC 13.2)"

prepend-path PATH $APPPATH
prepend-path LD_LIBRARY_PATH $APPPATH/lib
prepend-path LD_LIBRARY_PATH $APPPATH

setenv RSH_COMMAND "/usr/bin/ssh -x"

if { [ module-info mode load ] } {
    module load openmpi/gnu/4.1.8_gcc-13.2_cpu
} else {
    module unload openmpi/gnu/4.1.8_gcc-13.2_cpu
}
```

Ajuste `APPPATH` e o nome do módulo OpenMPI caso os diretórios ou a nomenclatura local sejam diferentes.

Defina a permissão do arquivo:

```bash
sudo chmod 644 /opt/modules/orca/6.1.1_shared_openmpi-4.1.8
```

O módulo realiza as seguintes ações:

- Adiciona o diretório do ORCA ao `PATH`.
- Adiciona os diretórios de bibliotecas do ORCA ao `LD_LIBRARY_PATH`.
- Define `RSH_COMMAND` como `/usr/bin/ssh -x`.
- Carrega automaticamente o módulo OpenMPI 4.1.8 compilado com GCC 13.2.
- Descarrega essa dependência quando o módulo ORCA é removido.

## 7. Validação do módulo

Carregue o módulo ORCA:

```bash
module purge
module load orca/6.1.1_shared_openmpi-4.1.8
```

Verifique os caminhos e as variáveis:

```bash
which orca
which mpirun
mpirun --version
echo "$MPI_ROOT"
echo "$RSH_COMMAND"
```

Na validação de referência, foram confirmados:

- Executável `orca` localizado no diretório de instalação do ORCA 6.1.1.
- Executável `mpirun` pertencente ao OpenMPI 4.1.8.
- `MPI_ROOT` apontando para a instalação do OpenMPI selecionada.
- `RSH_COMMAND` definido como `/usr/bin/ssh -x`.

## 8. Teste funcional serial

Foi utilizado um cálculo simples de uma molécula de água para verificar o funcionamento do executável.

Crie o arquivo `h2o.inp`:

```text
! B3LYP def2-SVP TightSCF

* xyz 0 1
O  0.000000  0.000000  0.000000
H  0.000000  0.000000  0.960000
H  0.930000  0.000000 -0.240000
*
```

Com o módulo carregado, execute:

```bash
orca h2o.inp
```

O cálculo de referência foi executado em uma alocação de recursos gerenciada por Slurm, com o ambiente de módulos carregado dentro do processo de execução. A forma de solicitar recursos deve ser adaptada às partições e políticas do sistema em que o software será instalado.

### Resultado validado

A execução serial terminou normalmente. O resultado apresentou:

```text
Sum of individual times          ...       16.724 sec
Startup calculation              ...        2.742 sec
SCF iterations                   ...       13.685 sec
Property calculations            ...        0.297 sec

****ORCA TERMINATED NORMALLY****

TOTAL RUN TIME: 0 days 0 hours 0 minutes 19 seconds 541 msec
```

Esse resultado confirma o carregamento do ambiente e a execução de um cálculo serial com ORCA 6.1.1.

## 9. Utilização

Para utilizar a instalação em um ambiente que tenha o módulo disponibilizado:

```bash
module load orca/6.1.1_shared_openmpi-4.1.8
```

Verifique o executável:

```bash
which orca
```

Execute um arquivo de entrada:

```bash
orca entrada.inp
```

Em ambientes gerenciados por escalonadores, os cálculos devem ser submetidos por meio do mecanismo de alocação de recursos adotado pelo sistema. O módulo ORCA carrega a dependência OpenMPI configurada para esta distribuição.

## 10. Escopo e limitações da validação

**Validado:**

- Instalação dos binários do ORCA 6.1.1.
- Disponibilização do módulo Tcl.
- Carregamento automático do OpenMPI 4.1.8.
- Verificação dos executáveis e das variáveis de ambiente.
- Execução serial do cálculo de referência com H₂O.
- Encerramento normal do cálculo.

**Ainda não validado neste procedimento:**

- Execução paralela com múltiplos processos MPI.
- Desempenho e escalabilidade em múltiplos nós.
- Compatibilidade com entradas e fluxos de trabalho específicos de cada usuário.

Não considere a execução MPI paralela validada com base apenas no teste serial descrito neste guia.

## 11. Referências

- [ORCA — Official Website](https://www.faccts.de/orca/)
- [Open MPI — Documentation](https://docs.open-mpi.org/)
- [Environment Modules](https://modules.readthedocs.io/)

---

Documento elaborado como guia técnico de instalação e consulta. Os caminhos apresentados são exemplos genéricos e devem ser adaptados ao ambiente de destino.
