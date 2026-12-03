# Amber 24.0.0 — procedimento de instalação

> **Tipo de registro:** procedimento parcial. Este documento contém as etapas de preparação e configuração CMake registradas para Amber 24.0.0. Não presume que a compilação ou a instalação tenham sido concluídas.

## 1. Objetivo

Documentar a configuração de Amber 24.0.0 e AmberTools com suporte a MPI, OpenMP e CUDA, utilizando compiladores GNU.

## 2. Pré-requisitos

- Linux x86-64.
- CMake.
- GCC, G++ e GFortran 12.4.
- OpenMPI 4.1.4.
- CUDA 12.6.
- Python 3 e pacotes Python exigidos pelo Amber, incluindo NumPy, SciPy, Matplotlib, Setuptools e Tkinter.
- Flex, Bison e GNU Make.

## 3. Preparação do ambiente

Disponibilize os compiladores GNU, MPI, CUDA e o ambiente Python antes de iniciar a configuração.

O procedimento registrado utilizou um ambiente Python existente e desabilitou o download automático do Miniconda.

Crie um diretório de compilação separado do código-fonte:

```bash
mkdir -p build
cd build
```

## 4. Compilação

A configuração CMake registrada habilitou GNU, MPI, OpenMP e CUDA:

```bash
cmake .. \
  -DCMAKE_INSTALL_PREFIX=/opt/amber/amber24 \
  -DCOMPILER=GNU \
  -DMPI=TRUE \
  -DOPENMP=TRUE \
  -DCUDA=TRUE \
  -DDOWNLOAD_MINICONDA=FALSE \
  -DPYTHON_EXECUTABLE=/opt/python/bin/python
```

Os caminhos de instalação e do interpretador Python são exemplos e devem ser ajustados ao ambiente de destino.

## 5. Instalação

O registro disponível documenta a preparação do diretório de build e a configuração CMake. Não há, no material consultado, uma sequência completa e inequívoca dos comandos de compilação e instalação para esta execução. Portanto, esta seção não acrescenta comandos presumidos.

## 6. Configuração

As opções registradas foram:

- Compilador: GNU.
- MPI: habilitado.
- OpenMP: habilitado.
- CUDA: habilitado.
- Download automático do Miniconda: desabilitado.
- Interpretador Python: definido explicitamente por `PYTHON_EXECUTABLE`.

## 7. Utilização

A configuração de ambiente para utilização deve ser realizada após a instalação efetiva, utilizando o script de ambiente fornecido pela distribuição Amber.

## 8. Limitações do registro

O material consultado comprova a execução da etapa de configuração CMake e a detecção de componentes do ambiente. Não comprova a conclusão da compilação nem da instalação. Este guia deve ser complementado quando houver registro dessas etapas.

## 9. Referências

- [Amber — página oficial](https://ambermd.org/)
- [Amber — documentação oficial](https://ambermd.org/Manuals.php)
- [Amber — opções comuns do CMake](https://ambermd.org/pmwiki/pmwiki.php/Main/CMake-Common-Options)
