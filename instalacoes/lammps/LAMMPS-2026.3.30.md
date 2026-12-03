# LAMMPS 2026.3.30 — NVHPC e CUDA

> **Tipo de registro:** procedimento de instalação documentado a partir de uma execução real. O conteúdo abaixo descreve configuração, compilação e instalação. A etapa de execução foi deixada fora deste guia.

## 1. Objetivo

Registrar o procedimento utilizado para configurar, compilar e instalar o LAMMPS com suporte a MPI, OpenMP e CUDA, utilizando o compilador NVIDIA HPC SDK.

## 2. Pré-requisitos

- Linux x86-64.
- CMake.
- NVIDIA HPC SDK 25.5.
- CUDA 12.9 fornecido pelo NVIDIA HPC SDK.
- MPI (HPC-X/OpenMPI).
- Python 3.
- Compiladores NVHPC: `nvc`, `nvc++` e `nvfortran`.
- Ferramentas de build, incluindo GNU Make.

## 3. Preparação do ambiente

Carregue ou configure o ambiente do NVIDIA HPC SDK e do MPI de forma que os compiladores, wrappers MPI e bibliotecas CUDA estejam disponíveis no `PATH`.

Defina a raiz do SDK:

```bash
export NVHPC=/opt/nvidia/hpc_sdk
```

Os caminhos acima são exemplos. Ajuste-os à instalação local do NVIDIA HPC SDK.

Crie um diretório de compilação separado do código-fonte:

```bash
mkdir -p build
cd build
```

## 4. Compilação

A configuração registrada habilitou MPI, OpenMP, bibliotecas compartilhadas e os pacotes GPU, KSPACE, MANYBODY, MISC, MOLECULE, MOLFILE, REPLICA e RIGID. A arquitetura CUDA selecionada foi `sm_89`, com precisão dupla.

```bash
cmake ../cmake \
  -DCMAKE_INSTALL_PREFIX=/opt/lammps/2026.3.30-nvhpc-25.5 \
  -DCMAKE_C_COMPILER=nvc \
  -DCMAKE_CXX_COMPILER=nvc++ \
  -DCMAKE_Fortran_COMPILER=nvfortran \
  -DMPI_C_COMPILER=mpicc \
  -DMPI_CXX_COMPILER=mpicxx \
  -DBUILD_MPI=ON \
  -DBUILD_OMP=ON \
  -DBUILD_SHARED_LIBS=ON \
  -DPKG_GPU=ON \
  -DPKG_KSPACE=ON \
  -DPKG_MANYBODY=ON \
  -DPKG_MISC=ON \
  -DPKG_MOLECULE=ON \
  -DPKG_MOLFILE=ON \
  -DPKG_REPLICA=ON \
  -DPKG_RIGID=ON \
  -DGPU_API=cuda \
  -DGPU_ARCH=sm_89 \
  -DGPU_MULTIARCH=yes \
  -DGPU_PREC=double \
  -DCUDA_TOOLKIT_ROOT_DIR=${NVHPC}/Linux_x86_64/25.5/cuda \
  -DCUDA_NVCC_FLAGS="--compiler-bindir=${NVHPC}/Linux_x86_64/25.5/compilers/bin/nvc++"
```

Compile com:

```bash
make -j"$(nproc)"
```

## 5. Instalação

A instalação foi direcionada ao prefixo informado em `CMAKE_INSTALL_PREFIX`. O registro de instalação contém a cópia do executável, bibliotecas, cabeçalhos, arquivos de dados e scripts de ambiente.

```bash
make install
```

Ajuste o proprietário e as permissões do diretório de instalação conforme a política do sistema. No procedimento registrado, as permissões foram ajustadas para permitir leitura e acesso aos arquivos pelos usuários.

## 6. Configuração

O LAMMPS foi instalado com bibliotecas compartilhadas. Para ambientes em que o carregador dinâmico não localize `liblammps.so`, configure o caminho da biblioteca no ambiente de execução, por exemplo:

```bash
export LD_LIBRARY_PATH=/opt/lammps/2026.3.30-nvhpc-25.5/lib64:${LD_LIBRARY_PATH}
```

O caminho deve corresponder ao prefixo efetivamente utilizado na instalação.

## 7. Utilização

O executável instalado é `lmp`, localizado no subdiretório `bin` do prefixo de instalação.

## 8. Limitações do registro

Este documento registra as etapas de configuração, compilação e instalação. Não inclui procedimentos de execução ou validação funcional. A disponibilidade de recursos específicos depende dos pacotes habilitados e das bibliotecas presentes no ambiente.

## 9. Referências

- [LAMMPS — documentação oficial](https://docs.lammps.org/)
- [LAMMPS — guia de compilação com CMake](https://docs.lammps.org/Build_cmake.html)
- [NVIDIA HPC SDK](https://developer.nvidia.com/hpc-sdk)
