# GCC - 15.1.0

Guia de compilação e instalação do conjunto de compiladores GNU (C, C++ e Fortran) a partir dos códigos-fonte, utilizando um instalador Bash e módulos Tcl/Lmod.

> **Status da validação:** o material de origem contém o instalador e as instruções de uso, mas não apresenta uma saída que comprove a conclusão da compilação ou um teste funcional do compilador. Por isso, este guia documenta o procedimento fornecido sem declarar a instalação como validada.

## 1. Objetivo

Compilar e instalar o GCC 15.1.0 e suas dependências em um prefixo definido pelo administrador, disponibilizando os compiladores C, C++ e Fortran por meio de um módulo de ambiente.

## 2. Pré-requisitos

- Sistema Linux com ferramentas de compilação.
- Bash.
- GNU Make.
- Lmod ou Environment Modules, com script de inicialização acessível.
- Permissão de escrita no prefixo de instalação ou uso de `sudo`.
- Arquivos-fonte dos seguintes componentes:

| Componente | Versão |
|---|---:|
| Binutils | 2.46.0 |
| GMP | 6.3.0 |
| MPFR | 4.2.2 |
| MPC | 1.4.1 |
| ISL | 0.24 |
| GCC | 15.1.0 |

## 3. Preparação do ambiente

Organize os arquivos compactados e o instalador em um mesmo diretório de trabalho. O instalador utiliza o diretório corrente (`pwd`) como origem dos pacotes.

Exemplo de estrutura:

```text
gcc-15.1/
├── binutils-2.46.0.tar.xz
├── gcc-15.1.0.tar.xz
├── gmp-6.3.0.tar.xz
├── isl-0.24.tar.bz2
├── mpc-1.4.1.tar.xz
├── mpfr-4.2.2.tar.xz
├── install.sh
└── modfile
```

O script de instalação recebe três parâmetros obrigatórios e um opcional:

- `--lmod`: caminho do script de inicialização do Lmod.
- `--prefix`: prefixo raiz de instalação.
- `--cores`: quantidade de tarefas paralelas do Make.
- `--sudo`: utiliza `sudo` nas operações de remoção e instalação.

## 4. Compilação

O instalador compila as dependências na seguinte ordem: Binutils, GMP, MPFR, MPC, ISL e, por último, GCC.

Execute a partir do diretório que contém os arquivos compactados e o script:

```bash
chmod +x install.sh

./install.sh \
    --lmod /path/to/lmod.sh \
    --prefix /opt/software \
    --cores 8 \
    --sudo
```

O exemplo usa oito tarefas de compilação. Ajuste o número de acordo com os recursos disponíveis.

O script configura o GCC com suporte às linguagens C, C++ e Fortran, bibliotecas compartilhadas e multilib. Os binários recebem o sufixo de versão `-15.1`; ao final, o instalador cria links simbólicos sem esse sufixo no diretório `bin`.

## 5. Instalação

O prefixo final definido pelo instalador é:

```text
<PREFIX>/compiler/gcc/15.1.0
```

Por exemplo, com `--prefix /opt/software`, o destino será:

```text
/opt/software/compiler/gcc/15.1.0
```

O parâmetro `--sudo` permite executar com privilégios administrativos as operações de remoção do destino e instalação dos componentes. Utilize-o somente quando necessário.

## 6. Configuração

O arquivo `modfile` fornecido define um módulo Tcl para GCC 15.1.0. Antes de utilizá-lo, ajuste o prefixo raiz para corresponder ao local real da instalação.

O módulo configura, entre outros:

- `PATH`, `MANPATH` e `LD_LIBRARY_PATH`;
- caminhos de inclusão e bibliotecas;
- `CC`, `CXX`, `FC` e `F77`;
- variáveis de localização de GMP, ISL, MPC e MPFR;
- a família de módulos `compiler`.

Exemplo de carregamento, após instalar o arquivo de módulo no MODULEPATH:

```bash
module load gcc/15.1.0
```

O nome e a localização do arquivo de módulo devem seguir a organização adotada pelo administrador do ambiente.

## 7. Validação

O registro de origem não contém saída de execução que comprove a conclusão do instalador nem resultados de testes funcionais. Portanto, a validação permanece pendente.

Após a instalação, execute os testes abaixo para verificar a resolução dos compiladores e suas versões:

```bash
module load gcc/15.1.0

gcc --version
g++ --version
gfortran --version

which gcc
which g++
which gfortran
```

Para validar a compilação de um programa simples em C:

```bash
cat > teste.c <<'EOF'
#include <stdio.h>

int main(void)
{
    printf("GCC funcionando\n");
    return 0;
}
EOF

gcc teste.c -o teste
./teste
```

Considere a instalação validada somente após confirmar que os três compiladores apresentam a versão esperada e que o programa de teste é compilado e executado corretamente.

## 8. Utilização

Após carregar o módulo, utilize os compiladores normalmente:

```bash
gcc programa.c -o programa
g++ programa.cpp -o programa
gfortran programa.f90 -o programa
```

## 9. Limitações

- A documentação de origem não comprova a execução completa do instalador.
- Não há resultado registrado dos testes de versão ou de compilação de programas.
- O arquivo de módulo precisa ser adaptado ao prefixo e à organização de módulos do ambiente de destino.
- O procedimento não inclui instalação de OpenMPI ou de outras bibliotecas externas.

## 10. Referências

- [GNU Compiler Collection](https://gcc.gnu.org/)
- [GNU Binutils](https://www.gnu.org/software/binutils/)
- [GNU GMP](https://gmplib.org/)
- [GNU MPFR](https://www.mpfr.org/)
- [GNU MPC](https://www.multiprecision.org/mpc/)
- [ISL - Integer Set Library](https://libisl.sourceforge.io/)
