# Gromacs - 2024.4

Guia de compilação e instalação do Gromacs 2024.4 com suporte a MPI, em duas variantes: CPU e CUDA. O procedimento foi organizado a partir dos comandos registrados no arquivo de origem. Os nomes de módulos e caminhos específicos do ambiente original foram substituídos por valores genéricos.

## 1. Objetivo

Documentar a compilação e instalação do Gromacs 2024.4 nas seguintes configurações:

- MPI com FFTW, sem CUDA.
- MPI com FFTW e suporte a CUDA.

## 2. Pré-requisitos

O registro de origem informa o uso dos seguintes componentes:

| Componente | Versão ou configuração registrada |
|---|---|
| Gromacs | 2024.4 |
| OpenMPI | 4.1.4 |
| GCC | Há divergência: o título indica 12.6, enquanto os módulos e parâmetros indicam 12.4 |
| FFTW | 3.3.10 |
| CUDA | 12.6, na variante com GPU |
| CMake | Necessário para configurar a compilação; versão não informada |
| Make | Utilizado para compilar e instalar |

É necessário que os módulos de compilador, MPI, FFTW e CUDA (na variante correspondente) estejam disponíveis e sejam compatíveis entre si.

## 3. Preparação do ambiente

Crie um diretório de compilação para cada variante e acesse o diretório de compilação do Gromacs, de modo que o comando `cmake ..` encontre o código-fonte no diretório pai.

Os nomes abaixo são marcadores: substitua-os pelos módulos equivalentes disponíveis no ambiente de destino.

### 3.1. Variante sem CUDA

Carregue o módulo FFTW compilado com OpenMPI:

```bash
module load <modulo-fftw-3.3.10-openmpi-4.1.4-gcc-12.4>
```

### 3.2. Variante com CUDA

Carregue o módulo FFTW compatível com OpenMPI e CUDA:

```bash
module load <modulo-fftw-3.3.10-openmpi-4.1.4-gcc-12.4-cuda-12.6>
```

## 4. Compilação

Execute a configuração CMake a partir do diretório de compilação, separadamente para cada variante.

### 4.1. MPI sem CUDA

Substitua o caminho de instalação pelo destino desejado:

```bash
cmake .. \
  -DCMAKE_INSTALL_PREFIX=<diretorio-de-instalacao> \
  -DGMX_MPI=on \
  -DGMX_USE_NVML=on \
  -DGMX_FFT_LIBRARY=fftw3 \
  -DGMX_DEFAULT_SUFFIX=OFF \
  -DGMX_BINARY_SUFFIX=_mpi \
  -DGMX_LIBS_SUFFIX=_mpi

make -j
```

### 4.2. MPI com CUDA

Substitua o caminho de instalação pelo destino desejado:

```bash
cmake .. \
  -DCMAKE_INSTALL_PREFIX=<diretorio-de-instalacao> \
  -DGMX_MPI=on \
  -DGMX_FFT_LIBRARY=fftw3 \
  -DGMX_DEFAULT_SUFFIX=OFF \
  -DGMX_BINARY_SUFFIX=_mpi \
  -DGMX_LIBS_SUFFIX=_mpi \
  -DGMX_GPU=CUDA \
  -DGMX_USE_NVML=on \
  -DGMX_CUDA_TARGET_SM="52;60;61;70" \
  -DGMX_CUDA_TARGET_COMPUTE="52;60;61;70"

make -j
```

As arquiteturas CUDA acima foram mantidas conforme o registro original. Verifique se correspondem às GPUs do ambiente de destino antes de compilar.

## 5. Instalação

Após a compilação de cada variante, execute:

```bash
sudo make install
```

O comando deve ser executado no mesmo diretório de compilação em que foi realizada a configuração CMake correspondente.

## 6. Configuração

O registro original informa os seguintes nomes de módulos de execução:

- Variante sem CUDA: `gromacs/2024.4_openmpi_gnu_sequana`.
- Variante com CUDA: `gromacs/2024.4_openmpi_gnu+cuda_sequana`.

Esses nomes são específicos do ambiente de origem e não devem ser usados literalmente em outro sistema. Na variante com CUDA, o arquivo original apresenta o nome do módulo, mas não registra explicitamente o comando `module load`.

## 7. Validação

O arquivo de origem não contém comandos de teste, saídas de execução ou resultados que comprovem a validação funcional das duas variantes.

Portanto, a compilação e a instalação estão documentadas, mas não é possível afirmar, com base no registro disponível, que os executáveis MPI ou o suporte CUDA tenham sido testados com sucesso.

## 8. Utilização

O registro de origem não apresenta exemplos de execução do Gromacs após a instalação. Consulte a documentação oficial para preparar e executar simulações com a configuração instalada.

## 9. Limitações e observações

- **Versão do GCC:** o título do registro original menciona GCC 12.6, mas os módulos FFTW e os diretórios de instalação registrados mencionam GCC 12.4. A versão efetivamente utilizada precisa ser confirmada.
- **PLUMED:** embora o nome do arquivo de origem mencione PLUMED, não há comandos, dependências, opções CMake ou testes relacionados à integração com PLUMED. Este guia não documenta essa integração.
- **Validação:** não foram fornecidas saídas de testes funcionais, de execução MPI ou de utilização de GPU.
- **CUDA:** as arquiteturas CUDA configuradas foram preservadas do registro original e precisam ser conferidas para o hardware de destino.
- **Ambiente de módulos:** os nomes de módulos originais são específicos do ambiente em que o procedimento foi registrado. Devem ser substituídos pelos módulos equivalentes no novo ambiente.

## 10. Referências

- [Documentação oficial do Gromacs 2024.4](https://manual.gromacs.org/2024.4/)
- [Guia oficial de instalação do Gromacs 2024.4](https://manual.gromacs.org/2024.4/install-guide/index.html)
