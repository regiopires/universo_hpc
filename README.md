# Universo HPC

Documentação técnica prática sobre computação de alto desempenho (HPC), computação científica, instalação de softwares e execução de aplicações em ambientes Linux.

Os guias priorizam procedimentos reproduzíveis, comandos utilizados e resultados efetivamente verificados. Caminhos, nomes de usuários, endereços e detalhes de infraestrutura de ambientes privados são substituídos por exemplos genéricos.

## Instalação de softwares

| Software | Guia |
|---|---|
| Alphafold | [Compilação e instalação](instalacoes/alphafold/AlphaFold.md) |
| Amber - 22 | [Compilação e instalação](instalacoes/amber/Amber-22-serial-GNU.md) |
| Fragment hotspots | [Compilação e instalação](instalacoes/fragment-hotspots/Fragment-Hotspots.md) |
| Gcc - 15.1.0 | [Compilação e instalação](instalacoes/gcc/GCC-15.1.0.md) |
| Gromacs - 2024.4 | [Compilação e instalação](instalacoes/gromacs/Gromacs-2024.4.md) |
| Gmx mmpbsa - 1.7.1 | [Compilação e instalação](instalacoes/gmx-mmpbsa/gmx_MMPBSA-1.7.1.md) |
| Orca - 6.1.1 | [Compilação e instalação](instalacoes/orca/ORCA-6.1.1.md) |
| Pluto - 4.4 + Chombo - 3.2 | [Compilação e instalação](instalacoes/pluto-chombo/PLUTO-4.4-Chombo-3.2.md) |

## Procedimentos parciais

Os documentos desta seção registram somente as etapas de instalação disponíveis nos materiais de origem. A configuração, compilação ou instalação final pode não estar concluída.

| Software | Guia | Situação |
|---|---|---|
| Amber - 24.0.0 | [Instalação](instalacoes/amber/Amber-24.0.0-procedimento-parcial.md) | Configuração CMake registrada |
| AmberTools - 25.0.0 | [Instalação](instalacoes/ambertools/AmberTools-25.0.0-procedimento-parcial.md) | Configuração CMake registrada |
| LAMMPS - 2026.3.30 | [Instalação](instalacoes/lammps/LAMMPS-2026.3.30.md) | Compilação e instalação registradas |

## Critérios de documentação

- Publicar somente procedimentos com base em registros de execução.
- Diferenciar claramente etapas realizadas, exemplos de uso e validações concluídas.
- Não apresentar testes não executados como resultados comprovados.
- Não incluir dados pessoais, nomes de instituições, clusters, hosts, endereços IP ou caminhos internos.
- Omitir tentativas malsucedidas, erros corrigidos e etapas temporárias de depuração que não sejam necessárias para reproduzir o procedimento.

## Observação

Versões de software, dependências, URLs de download e requisitos de hardware podem mudar. Consulte sempre a documentação oficial dos projetos antes de reproduzir os procedimentos.
