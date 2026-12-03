# PLUTO 4.4 com Chombo 3.2 — compilação e teste

Este guia reúne o procedimento registrado para compilar o Chombo 3.2 e integrá-lo ao PLUTO 4.4, com suporte MPI e HDF5. Os caminhos específicos foram substituídos por variáveis e exemplos genéricos.

## 1. Estrutura de diretórios

Uma organização possível para os fontes é:

```text
pluto/
├── Lib/
│   ├── Chombo-3.2/
│   └── chombo-3.2-patch.tar.gz
├── Src/
├── Test_Problems/
└── Config/
```

O arquivo de patch deve corresponder à versão do PLUTO utilizada.

## 2. Obter e preparar o Chombo 3.2

Obtenha o código-fonte do Chombo 3.2. O procedimento registrado utilizou a revisão 23352 do repositório SVN:

```bash
svn checkout -r 23352 \
  https://anag-repo.lbl.gov/svn/Chombo/release/3.2 \
  Chombo-3.2
```

Também é possível utilizar uma cópia previamente obtida do código-fonte.

Aplique o patch fornecido pela distribuição do PLUTO:

```bash
tar xzvf chombo-3.2-patch.tar.gz -C Chombo-3.2/
```

## 3. Configurar HDF5 e compilar o Chombo

Acesse o diretório da biblioteca:

```bash
cd Chombo-3.2/lib
make setup
```

Edite `mk/Make.defs.local` para apontar para a instalação HDF5 disponível no sistema. Exemplo com variáveis de ambiente:

```make
USE_HDF = TRUE
HDFINCFLAGS = -I$(HDF5_ROOT)/include
HDFLIBFLAGS = -L$(HDF5_ROOT)/lib -lhdf5 -lz
```

Defina `HDF5_ROOT` para a raiz da instalação HDF5 e compile a biblioteca.

Para problemas 2D:

```bash
make MPI=TRUE lib
```

Para problemas 3D:

```bash
make DIM=3 MPI=TRUE lib
```

## 4. Configurar o PLUTO para utilizar Chombo

Acesse o diretório do problema que será configurado e execute:

```bash
python "$PLUTO_DIR/setup.py" --with-chombo
```

No menu interativo de configuração:

1. Selecione a opção de configuração do problema.
2. Defina a dimensão desejada (2D ou 3D).
3. Selecione o arquivo de definições MPI apropriado para Linux.
4. Salve a configuração com o nome do problema.
5. Encerre o configurador.

## 5. Configurar a ligação com HDF5

Revise o Makefile gerado pelo configurador para garantir que as opções de ligação incluam as bibliotecas HDF5 e zlib:

```make
-lhdf5 -lz
```

Os caminhos de inclusão e bibliotecas devem corresponder à instalação HDF5 escolhida no sistema.

## 6. Compilar e executar um problema de teste

O problema Sod foi utilizado como teste funcional.

Acesse o diretório correspondente na árvore de testes do PLUTO:

```bash
cd "$PLUTO_DIR/Test_Problems/HD/Sod"
```

Execute o programa:

```bash
./pluto
```

## 7. Resultado registrado

A execução do problema Sod foi concluída com sucesso, utilizando cinco níveis de refinamento adaptativo de malha (AMR).

Foram gerados arquivos HDF5 de dados e checkpoints, incluindo:

- `data.0000.hdf5` até `data.0011.hdf5`
- `chk.0000.hdf5`
- `chk.0001.hdf5`

Esse resultado confirma a execução do caso de teste documentado. Outros problemas, dimensões e configurações de paralelismo devem ser validados separadamente.

## Referências

- [PLUTO — site oficial](https://plutocode.ph.unito.it/)
- [Chombo — documentação e código-fonte](https://github.com/GRChombo/Chombo)
