# gmx_MMPBSA 1.7.1 — instalação e validação em ambiente HPC

Este documento descreve a criação de um ambiente Conda para o gmx_MMPBSA e a validação das dependências com um exemplo disponibilizado pelo próprio projeto. Os caminhos de diretório e os parâmetros de escalonamento são genéricos e devem ser adaptados ao sistema utilizado.

## 1. Versões registradas

| Componente | Versão |
|---|---:|
| gmx_MMPBSA | 1.7.1 |
| Python | 3.12.16 |
| AmberTools | 26.0 |
| GROMACS | 2026.3 |
| Open MPI | 5.0.11 |
| mpi4py | 4.1.2 |

As versões foram verificadas no ambiente instalado. A compatibilidade deve ser reavaliada quando forem utilizadas versões diferentes.

## 2. Pré-requisitos

- Linux x86-64.
- Conda ou distribuição compatível.
- Compiladores e bibliotecas de sistema exigidos pelas dependências, quando aplicável.
- Acesso à internet para obter o arquivo de ambiente e os pacotes.
- Para execução em GPU ou múltiplos nós, recursos e configuração de MPI/GPU disponíveis no sistema.

## 3. Obter a configuração do projeto

Crie um diretório de trabalho e baixe o arquivo de ambiente mantido pelo projeto:

```bash
mkdir -p "$HOME/software/gmx_mmpbsa"
cd "$HOME/software/gmx_mmpbsa"

wget https://valdes-tresanco-ms.github.io/gmx_MMPBSA/dev/env.yml
```

O arquivo `env.yml` especifica canais Conda e dependências utilizadas para criar o ambiente.

## 4. Criar e ativar o ambiente

Utilize um prefixo exclusivo para evitar conflitos com outros ambientes:

```bash
export ENV_PREFIX="$HOME/conda-env/gmx_MMPBSA"

conda env create \
  --prefix "$ENV_PREFIX" \
  --file env.yml

conda activate "$ENV_PREFIX"
```

A resolução das dependências e a instalação do pacote principal foram concluídas com sucesso no procedimento registrado.

## 5. Conferir os pacotes instalados

As versões identificadas no ambiente foram:

- gmx_MMPBSA 1.7.1
- Python 3.12.16
- AmberTools 26.0
- GROMACS 2026.3
- Open MPI 5.0.11
- mpi4py 4.1.2

Confira as versões no ambiente que acabou de ativar:

```bash
conda list | grep -E '^(gmx-mmpbsa|python|ambertools|gromacs|openmpi|mpi4py)[[:space:]]'
```

## 6. Verificar GROMACS

```bash
which gmx
gmx --version
```

No ambiente validado, o executável foi fornecido pelo próprio ambiente Conda. A compilação identificada utilizava:

- Precisão mista.
- SIMD AVX2_256.
- Suporte a OpenMP.
- Suporte a OpenCL.
- FFTW 3.3.11.
- Biblioteca MPI interna do GROMACS (`thread_mpi`).

Essas características descrevem a compilação observada e podem variar conforme a plataforma e a versão instalada.

## 7. Verificar AmberTools

Confira os executáveis principais:

```bash
which cpptraj
cpptraj -h

which sander
```

No ambiente validado, os executáveis `cpptraj` e `sander` estavam disponíveis. A tela de ajuda do CPPTRAJ foi exibida normalmente.

## 8. Executar o teste funcional do projeto

O projeto disponibiliza um comando para executar exemplos de teste. O exemplo Protein-Protein foi executado com dois processos:

```bash
gmx_MMPBSA_test -t 4 -n 2 -ng -f WORK
```

Parâmetros utilizados:

| Parâmetro | Finalidade |
|---|---|
| `-t 4` | Seleciona o exemplo Protein-Protein |
| `-n 2` | Define dois processos para a execução MPI |
| `-ng` | Não abre a interface gráfica de análise |
| `-f WORK` | Define o diretório de trabalho dos exemplos |

Resultado registrado:

```text
Example          STATE
Protein-Protein  DONE
```

O estado `DONE` confirma a conclusão do exemplo Protein-Protein.

## 9. Exemplo de alocação com Slurm

Também foi realizada uma alocação de dois nós, com uma GPU por nó, para verificar a disponibilidade dos recursos e a inicialização do ambiente MPI remoto.

Modelo genérico de solicitação de recursos:

```bash
#!/bin/bash
#SBATCH --job-name=gmx_mmpbsa_check
#SBATCH --partition=<particao_gpu>
#SBATCH --nodes=2
#SBATCH --ntasks=2
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=4
#SBATCH --gres=gpu:1
#SBATCH --time=00:20:00
#SBATCH --output=gmx_mmpbsa_%j.out
#SBATCH --error=gmx_mmpbsa_%j.err

srun -N 2 -n 2 --ntasks-per-node=1 --cpus-per-task=4 --gres=gpu:1 \
  bash -c 'echo "HOST=$(hostname)"; nvidia-smi -L'
```

No teste registrado, os dois nós foram alocados, uma GPU foi identificada em cada nó e o job terminou com estado `COMPLETED` e código de saída `0:0`. O runtime Open MPI foi iniciado no segundo nó.

**Limite da validação:** a saída registrada não demonstrou explicitamente o mapeamento dos ranks da aplicação entre os nós. Portanto, a alocação dos recursos e a inicialização do runtime MPI não devem ser interpretadas como prova de que o cálculo gmx_MMPBSA foi distribuído entre os dois nós. O teste funcional Protein-Protein e o teste de alocação são verificações distintas.

A utilização efetiva de GPU pelo GROMACS também não foi comprovada pelo registro disponível.

## 10. Faixas de compatibilidade registradas

A documentação do projeto consultada durante a instalação indicava as seguintes faixas:

| Componente | Faixa informada pelo projeto | Versão instalada |
|---|---|---:|
| Python | >= 3.11 e < 3.13 | 3.12.16 |
| AmberTools | >= 24.8 e < 27 | 26.0 |
| GROMACS | >= 2022 e < 2027 | 2026.3 |

As versões instaladas estavam dentro das faixas indicadas na documentação consultada naquele momento. Consulte a documentação atual do projeto antes de reproduzir o ambiente.

## 11. Resumo da validação

- Ambiente Conda criado com o arquivo `env.yml`.
- gmx_MMPBSA 1.7.1 instalado.
- Python, AmberTools, GROMACS, Open MPI e mpi4py identificados.
- Executáveis CPPTRAJ e SANDER disponíveis.
- Exemplo Protein-Protein concluído com estado `DONE`.
- Alocação de dois nós e identificação de uma GPU em cada nó concluídas.
- Job de alocação finalizado com `COMPLETED` e código `0:0`.

Não foram comprovados neste procedimento o mapeamento efetivo dos ranks do cálculo entre nós nem o uso efetivo da GPU pelo GROMACS.

## Referências

- [gmx_MMPBSA — repositório oficial](https://github.com/Valdes-Tresanco-MS/gmx_MMPBSA)
- [Documentação do gmx_MMPBSA](https://valdes-tresanco-ms.github.io/gmx_MMPBSA/)
- [Arquivo de ambiente do projeto](https://valdes-tresanco-ms.github.io/gmx_MMPBSA/dev/env.yml)
