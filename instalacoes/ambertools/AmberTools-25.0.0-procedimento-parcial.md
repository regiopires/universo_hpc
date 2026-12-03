# AmberTools 25.0.0 — procedimento de instalação

> **Tipo de registro:** procedimento parcial. O material disponível documenta a configuração do AmberTools 25.0.0 com CMake. Não há comprovação de que a compilação e a instalação tenham sido concluídas.

## 1. Objetivo

Registrar a configuração do AmberTools 25.0.0 com suporte a MPI, OpenMP e CUDA, utilizando compiladores GNU.

## 2. Pré-requisitos

- Linux x86-64.
- Python 3.
- CMake.
- Compiladores GNU.
- MPI.
- CUDA.
- GNU Make.
- Dependências Python e bibliotecas requeridas pelo AmberTools.

## 3. Preparação do ambiente

Disponibilize os compiladores GNU, wrappers MPI, CUDA e Python no ambiente.

O procedimento registrado utilizou uma árvore de código-fonte específica do AmberTools 25 e desabilitou a verificação e a aplicação automática de atualizações, bem como o download do Miniconda.

Defina os diretórios de origem e instalação:

```bash
export AMBERTOOLS_SRC=/opt/src/ambertools25_src
export AMBERTOOLS_PREFIX=/opt/amber/ambertools25
```

Os caminhos são exemplos e devem ser adaptados.

## 4. Compilação

A etapa registrada executou o script de configuração `configure_cmake.py` com as opções GNU, MPI, CUDA e OpenMP:

```bash
python3 configure_cmake.py \
  --source="${AMBERTOOLS_SRC}" \
  --prefix="${AMBERTOOLS_PREFIX}" \
  --compiler=gnu \
  --no-check-updates \
  --no-apply-updates \
  --no-miniconda \
  --mpi \
  --cuda \
  --openmp
```

A configuração identificou que somente o AmberTools seria construído, pois a árvore de código-fonte do Amber não estava presente naquela configuração.

## 5. Instalação

O material consultado registra a configuração CMake e a identificação das opções de compilação. Não apresenta uma sequência comprovada de compilação e instalação concluída. Por esse motivo, esta seção não acrescenta comandos que não constam do registro.

## 6. Configuração

Opções registradas:

- Compilador GNU.
- MPI habilitado.
- CUDA habilitado.
- OpenMP habilitado.
- Comunicação GPU Direct via MVAPICH2GDR desabilitada.
- Interface gráfica habilitada.
- QUICK habilitado.
- ReaxFF PuReMD habilitado.
- Instalação de testes solicitada na configuração.
- Programas Python habilitados.
- Download do Miniconda desabilitado.
- Verificação e aplicação automática de atualizações desabilitadas.
- Tipo de build Release.

## 7. Utilização

Após a instalação, o ambiente do AmberTools pode ser configurado por meio do script `amber.sh` gerado no prefixo de instalação:

```bash
source /opt/amber/ambertools25/amber.sh
```

O comando acima representa a forma de ativação documentada pelo projeto; o arquivo somente estará disponível após a instalação.

## 8. Limitações do registro

O registro confirma a execução da configuração e a identificação da distribuição como AmberTools 25.0.0. Não comprova compilação nem instalação concluídas. O prefixo deve ser confirmado no momento de retomar o procedimento.

## 9. Referências

- [Amber — página oficial](https://ambermd.org/)
- [Amber — documentação oficial](https://ambermd.org/Manuals.php)
- [Amber — opções comuns do CMake](https://ambermd.org/pmwiki/pmwiki.php/Main/CMake-Common-Options)
