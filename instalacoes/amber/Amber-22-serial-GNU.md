# Amber 22 — compilação e instalação serial com GNU

Este guia descreve a configuração, compilação e instalação do Amber 22 em modo serial, utilizando o compilador GNU e sem aceleração CUDA, MPI ou OpenMP.

O procedimento foi organizado a partir de um registro de instalação. Prefixos e diretórios foram substituídos por variáveis genéricas.

## 1. Pré-requisitos

- Código-fonte do Amber 22.
- CMake 3.17.3 ou compatível com a versão do código-fonte.
- Compilador GNU com suporte às linguagens exigidas pelo projeto.
- Ambiente Python disponível, mesmo com a compilação do suporte Python desabilitada na configuração apresentada.
- Diretório de instalação com permissões adequadas.

## 2. Definir os diretórios

Ajuste os caminhos para a organização do sistema:

```bash
export AMBERHOME="/caminho/para/amber22_src"
export AMBERPREFIX="/caminho/para/instalacao/amber22"
export AMBER_PYTHON="/caminho/para/python"
```

- `AMBERHOME`: diretório do código-fonte.
- `AMBERPREFIX`: prefixo de instalação.
- `AMBER_PYTHON`: interpretador Python utilizado na configuração CMake.

## 3. Configurar a compilação

Crie um diretório de build e execute o CMake:

```bash
mkdir -p build
cd build

cmake "$AMBERHOME" \
  -DCMAKE_INSTALL_PREFIX="$AMBERPREFIX" \
  -DCOMPILER=GNU \
  -DMPI=FALSE \
  -DCUDA=FALSE \
  -DOPENMP=FALSE \
  -DBUILD_GUI=TRUE \
  -DINSTALL_TESTS=TRUE \
  -DBUILD_PYTHON=FALSE \
  -DDOWNLOAD_MINICONDA=FALSE \
  -DCHECK_UPDATES=TRUE \
  -DAPPLY_UPDATES=FALSE \
  -DCOLOR_CMAKE_MESSAGES=TRUE \
  -DPYTHON_EXECUTABLE="$AMBER_PYTHON"
```

Essa configuração seleciona:

| Opção | Configuração |
|---|---|
| Compilador | GNU |
| MPI | Desabilitado |
| CUDA | Desabilitado |
| OpenMP | Desabilitado |
| Interface gráfica | Habilitada |
| Instalação dos testes | Habilitada |
| Suporte Python do Amber | Desabilitado |
| Download automático do Miniconda | Desabilitado |
| Verificação de atualizações | Habilitada |
| Aplicação automática de atualizações | Desabilitada |

## 4. Compilar

Com a configuração concluída:

```bash
make -j
```

## 5. Instalar

Execute a instalação:

```bash
sudo make install
```

O comando pressupõe que o prefixo de instalação exige privilégios administrativos. Se o prefixo pertencer ao usuário que realiza a compilação, utilize a forma de instalação apropriada às permissões desse diretório.

## 6. Escopo deste procedimento

Este documento cobre exclusivamente a configuração serial com GNU, sem MPI, CUDA ou OpenMP. As opções de compilação paralela e com GPU não fazem parte deste guia.

## Referências

- [Amber — documentação oficial](https://ambermd.org/)
- [Amber — código-fonte e atualizações](https://ambermd.org/GetAmber.php)
