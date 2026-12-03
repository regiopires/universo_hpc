# Fragment Hotspots — instalação e uso em ambiente Linux

Este guia descreve a instalação do Fragment Hotspots com GHECOM, Python/Conda e componentes de dados da Cambridge Crystallographic Data Centre (CCDC). Os caminhos foram generalizados. O uso dos componentes CCDC depende das licenças aplicáveis.

## 1. Componentes utilizados

- Fragment Hotspots.
- GHECOM.
- Python 3.9.
- RDKit.
- BioPython.
- CSD Python API 3.4.1.
- Dados CCDC: Isostar, CSD, CrossMiner e dados associados.

## 2. Obter e compilar o GHECOM

Clone o repositório e compile o código:

```bash
export SOFTWARE_DIR="$HOME/softwares"
mkdir -p "$SOFTWARE_DIR"
cd "$SOFTWARE_DIR"

git clone https://github.com/kawabata-takeshi/ghecom_test.git
cd ghecom_test/src

make
```

Após a compilação, localize o executável GHECOM e registre seu caminho para configurar o ambiente.

## 3. Criar o ambiente Conda

Crie um ambiente com Python 3.9 e as dependências utilizadas:

```bash
export ENV_PREFIX="$HOME/conda-env/hotspots"

conda create \
  --prefix "$ENV_PREFIX" \
  python=3.9 \
  rdkit \
  biopython \
  csd-python-api=3.4.1 \
  -c defaults \
  -c conda-forge \
  -c https://conda.ccdc.cam.ac.uk

conda activate "$ENV_PREFIX"
```

A instalação da CSD Python API requer acesso ao canal Conda da CCDC e aceitação dos termos e condições correspondentes.

## 4. Instalar Fragment Hotspots

Obtenha o código-fonte e instale o pacote:

```bash
cd "$SOFTWARE_DIR"

git clone https://github.com/prcurran/hotspots.git
cd hotspots

python -m pip install .
```

## 5. Instalar os componentes de dados CCDC

Defina o diretório onde a distribuição CCDC está instalada. O executável de manutenção deve estar disponível nesse diretório.

```bash
export CCDC_INSTALL_DIR="$HOME/softwares/CCDC"
cd "$CCDC_INSTALL_DIR"
```

Os componentes utilizados no procedimento foram instalados com:

```bash
./ccdc-maintenance-tool.new install uk.ac.cam.ccdc.data.isostar -c --accept-licenses --confirm-command

./ccdc-maintenance-tool.new install uk.ac.cam.ccdc.data.csd -c --accept-licenses --confirm-command

./ccdc-maintenance-tool.new install uk.ac.cam.ccdc.csd.crossminer -c --accept-licenses --confirm-command

./ccdc-maintenance-tool.new install uk.ac.cam.ccdc.data.crossminer -c --accept-licenses --confirm-command
```

Confirme previamente que a versão da ferramenta de manutenção e os identificadores dos componentes continuam válidos para a distribuição CCDC utilizada.

## 6. Configurar variáveis de ambiente

Crie o script executado automaticamente ao ativar o ambiente Conda:

```bash
mkdir -p "$ENV_PREFIX/etc/conda/activate.d"

cat > "$ENV_PREFIX/etc/conda/activate.d/env_vars.sh" <<'EOF'
#!/bin/bash
export CSDHOME="$HOME/softwares/CCDC"
export CCDC_DATA="$CSDHOME/ccdc-data"
export GHECOM_EXE="$HOME/softwares/ghecom_test/src/ghecom"
export LD_LIBRARY_PATH="$CONDA_PREFIX/lib:$CONDA_PREFIX/lib/python3.9/site-packages/ccdc/_lib:$LD_LIBRARY_PATH"
EOF

chmod +x "$ENV_PREFIX/etc/conda/activate.d/env_vars.sh"
```

Ajuste `GHECOM_EXE`, `CSDHOME` e `CCDC_DATA` para os caminhos efetivos da instalação. O caminho do executável GHECOM deve apontar para o arquivo produzido pela compilação.

## 7. Executar o processamento

Ative o ambiente:

```bash
conda activate "$ENV_PREFIX"
```

Execute o script de saída JSON do pacote, informando o diretório que contém as estruturas:

```bash
python "$HOME/softwares/hotspots/hotspots_json_out.py" \
  "/caminho/para/diretorio_de_estruturas" \
  -s
```

## 8. Exemplo de submissão com Slurm

O exemplo abaixo é um modelo genérico de execução em CPU. Ajuste partição, recursos e caminhos de acordo com o sistema utilizado.

```bash
#!/bin/bash
#SBATCH --job-name=fragment_hotspots
#SBATCH --partition=<particao_cpu>
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=24:00:00
#SBATCH --output=hotspots_%j.out
#SBATCH --error=hotspots_%j.err

source <caminho_conda>/etc/profile.d/conda.sh
conda activate "$HOME/conda-env/hotspots"

python "$HOME/softwares/hotspots/hotspots_json_out.py" \
  "/caminho/para/estruturas" \
  -s

conda deactivate
```

## 9. Resultados gerados

O processamento pode gerar, entre outros, os seguintes arquivos:

- `<id>_hotspots.json`: resultados principais.
- `<id>_hotspots.pse`: sessão PyMOL.
- `<id>_hotspots.py`: script PyMOL.
- `apolar/`: mapas apolares.
- `donor/`: mapas de doadores.
- `acceptor/`: mapas de aceptores.

O diretório de saída depende da estrutura processada e das opções utilizadas.

## 10. Validação registrada

A instalação foi registrada como concluída e testada com a estrutura `3trk.cif`.

O registro também informa um tempo aproximado de 6 a 7 minutos por estrutura no ambiente utilizado. Esse valor é apenas uma referência observada e pode variar conforme tamanho da estrutura, recursos computacionais, versão dos bancos de dados e configuração do software.

O procedimento não deve ser considerado validado em outras versões de Python, CSD, GHECOM ou Fragment Hotspots sem repetir os testes.

## Referências

- [Fragment Hotspots — repositório oficial](https://github.com/prcurran/hotspots)
- [Tutorial Fragment Hotspots](https://prcurran.github.io/hotspots/tutorial.html)
- [GHECOM — repositório](https://github.com/kawabata-takeshi/ghecom_test)
- [CCDC — documentação e produtos](https://www.ccdc.cam.ac.uk/)
