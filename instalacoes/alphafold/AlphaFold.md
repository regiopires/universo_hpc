# AlphaFold — instalação e uso em ambiente HPC

Este guia reúne um procedimento de instalação do AlphaFold em ambiente Linux com gerenciador Conda e GPU NVIDIA. Os caminhos são exemplos genéricos e devem ser adaptados à organização de diretórios disponível no sistema.

## 1. Componentes utilizados

- Python 3.9
- JAX 0.4.20
- jaxlib 0.4.20 com suporte CUDA 11 e cuDNN 8.6
- NumPy 1.23.5
- SciPy 1.10.1
- BioPython 1.83
- TensorFlow CPU 2.12.0
- dm-haiku 0.0.10
- ml-collections 0.1.1
- absl-py 1.4.0
- immutabledict 2.2.5
- pandas 2.0.3

As versões acima registram a combinação utilizada no procedimento. A compatibilidade entre JAX, CUDA, cuDNN e o driver NVIDIA deve ser conferida antes de reproduzir a instalação em outro sistema.

## 2. Criar o ambiente Conda

Defina um prefixo para o ambiente:

```bash
export ENV_PREFIX="$HOME/conda-env/alphafold"

conda create \
  --prefix "$ENV_PREFIX" \
  python=3.9 \
  -c defaults \
  -c conda-forge

conda activate "$ENV_PREFIX"
```

## 3. Instalar as dependências Python

Atualize o instalador e instale as versões utilizadas:

```bash
python -m pip install --upgrade pip

python -m pip install jax==0.4.20

python -m pip install \
  jaxlib==0.4.20+cuda11.cudnn86 \
  -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html

python -m pip install \
  numpy==1.23.5 \
  scipy==1.10.1 \
  biopython==1.83 \
  ml-collections==0.1.1 \
  absl-py==1.4.0 \
  tensorflow-cpu==2.12.0 \
  dm-haiku==0.0.10 \
  immutabledict==2.2.5 \
  pandas==2.0.3
```

## 4. Obter o código-fonte

```bash
export SOFTWARE_DIR="$HOME/softwares"
mkdir -p "$SOFTWARE_DIR"
cd "$SOFTWARE_DIR"

git clone https://github.com/google-deepmind/alphafold.git
cd alphafold
```

### Ajuste de compatibilidade registrado

Na instalação documentada foi necessário disponibilizar `data_structures` na importação do Haiku em `alphafold/model/modules.py`.

O ajuste aplicado foi:

```bash
sed -i \
  's/import haiku as hk/import haiku as hk\nfrom haiku import data_structures/' \
  alphafold/model/modules.py
```

Esse ajuste é específico da combinação de versões utilizada. Antes de aplicá-lo em outra versão do AlphaFold, confira o conteúdo atual do arquivo e as instruções oficiais do projeto.

## 5. Preparar os bancos de dados

Defina um diretório dedicado:

```bash
export DB_DIR="$HOME/alphafold_databases"
mkdir -p "$DB_DIR"
cd "$DB_DIR"
```

Os comandos abaixo registram as fontes e os arquivos utilizados no procedimento.

### UniRef90

```bash
wget https://ftp.uniprot.org/pub/databases/uniprot/uniref/uniref90/uniref90.fasta.gz
gunzip uniref90.fasta.gz
```

### UniProt Swiss-Prot

```bash
wget https://ftp.ebi.ac.uk/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz
gunzip uniprot_sprot.fasta.gz
```

### PDB70

```bash
wget http://wwwuser.gwdg.de/~compbiol/data/hhsuite/databases/hhsuite_dbs/old-releases/pdb70_from_mmcif_200401.tar.gz
tar -xzf pdb70_from_mmcif_200401.tar.gz
```

### BFD

```bash
wget https://bfd.mmseqs.com/bfd_metaclust_clu_complete_id30_c90_final_seq.sorted_opt.tar.gz
tar -xzf bfd_metaclust_clu_complete_id30_c90_final_seq.sorted_opt.tar.gz
```

### MGnify

```bash
wget https://ftp.ebi.ac.uk/pub/databases/metagenomics/peptide_database/2022_05/mgy_clusters_2022_05.fa.gz
gunzip mgy_clusters_2022_05.fa.gz
```

Os bancos de dados ocupam grande volume de armazenamento. Verifique espaço disponível, integridade dos arquivos e versões atuais das bases antes de iniciar novos downloads. Alguns endereços e conjuntos de dados podem ser atualizados pelos respectivos provedores.

## 6. Configurar variáveis de ambiente

Crie o script de ativação automática do Conda:

```bash
mkdir -p "$ENV_PREFIX/etc/conda/activate.d"

cat > "$ENV_PREFIX/etc/conda/activate.d/env_vars.sh" <<'EOF'
#!/bin/bash
export ALPHAFOLD_DIR="$HOME/softwares/alphafold"
export ALPHAFOLD_DB_DIR="$HOME/alphafold_databases"
export PATH="$ALPHAFOLD_DIR:$PATH"
EOF

chmod +x "$ENV_PREFIX/etc/conda/activate.d/env_vars.sh"
```

Ao ativar o ambiente, as variáveis serão carregadas automaticamente.

## 7. Executar o AlphaFold

Ative o ambiente e acesse o diretório do código:

```bash
conda activate "$ENV_PREFIX"
cd "$ALPHAFOLD_DIR"
```

Execute substituindo os caminhos de entrada e saída:

```bash
python run_alphafold.py \
  --fasta_paths="/caminho/para/sequencia.fasta" \
  --output_dir="/caminho/para/resultados" \
  --data_dir="$ALPHAFOLD_DB_DIR" \
  --model_preset=monomer \
  --max_template_date=2024-01-01
```

A data de corte de templates deve ser definida de acordo com o objetivo científico do estudo. O valor apresentado reproduz o exemplo usado no procedimento original, não uma recomendação universal.

## 8. Exemplo de submissão com Slurm

O exemplo abaixo é um modelo de job para uma execução em um nó com uma GPU. Ajuste partição, recursos, caminhos e limites de tempo conforme as regras do seu sistema.

```bash
#!/bin/bash
#SBATCH --job-name=alphafold
#SBATCH --partition=<particao_gpu>
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --gres=gpu:1
#SBATCH --time=48:00:00
#SBATCH --output=alphafold_%j.out
#SBATCH --error=alphafold_%j.err

source <caminho_conda>/etc/profile.d/conda.sh
conda activate "$HOME/conda-env/alphafold"

export ALPHAFOLD_DIR="$HOME/softwares/alphafold"
export ALPHAFOLD_DB_DIR="$HOME/alphafold_databases"

python "$ALPHAFOLD_DIR/run_alphafold.py" \
  --fasta_paths="/caminho/para/sequencia.fasta" \
  --output_dir="/caminho/para/resultados" \
  --data_dir="$ALPHAFOLD_DB_DIR" \
  --model_preset=monomer \
  --max_template_date=2024-01-01

conda deactivate
```

## 9. Resultados

Entre os arquivos e diretórios que podem ser produzidos estão:

- `ranked_0.pdb`: modelo ranqueado em primeiro lugar.
- `ranking_debug.json`: informações de ranking.
- `features.pkl`: características calculadas para a entrada.
- `timings.json`: tempos registrados durante a execução.
- `msas/`: alinhamentos de sequência múltipla.

## 10. Verificação e escopo

A instalação descrita foi registrada como concluída e testada no ambiente original. O registro disponível não detalha a sequência de comandos nem a saída de um teste funcional específico; por isso, este guia não afirma que uma execução de predição completa foi validada por este procedimento.

Antes de usar os resultados em produção, valide a instalação com uma sequência de referência, confira os arquivos gerados e confirme que JAX reconhece a GPU esperada.

## Referências

- [AlphaFold — repositório oficial](https://github.com/google-deepmind/alphafold)
- [Documentação oficial do AlphaFold](https://github.com/google-deepmind/alphafold/blob/main/README.md)
- [JAX — instalação com CUDA](https://github.com/jax-ml/jax#installation)
