# Ambientes de compilação

A máquina Egeon possui ambientes de compilação GNU e Intel. Seguindo orientações do Grupo de Computação Científica (GCC, agradecimentos ao Deniz Eiras e ao Luiz Flávio), os ambientes para o uso destes compiladores são os seguintes:

## GNU

```
Currently Loaded Modules:
  1) gnu9/9.4.0   3) openmpi4/4.1.1   5) netcdf-fortran/4.5.3   7) hwloc/2.5.0
  2) ucx/1.11.2   4) netcdf/4.7.4     6) phdf5/1.10.8           8) libfabric/1.13.0
```

## Intel

```
Currently Loaded Modules:
  1) tbb/2021.5.1           5) mkl/2022.0.2     9) phdf5/1.10.8          13) hwloc/2.5.0
  2) compiler-rt/2022.0.2   6) intel/2022.0.2  10) netcdf/4.7.4
  3) oclfpga/2022.0.2       7) mpi/2021.5.1    11) netcdf-cxx/4.3.1
  4) compiler/2022.0.2      8) impi/2021.5.1   12) netcdf-fortran/4.5.3
```

## Aliases para os ambientes

Para facilitar a configuração destes ambientes, sugere-se a criação das aliases abaixo. Estes comando podem ser adicionados no arquivo `$USER/.aliases`:

```
alias mclean='module purge; \
              module load autotools; \
              module load prun/2.2; \
              module load gnu9/9.4.0; \
              module load hwloc/2.5.0; \
              module load ucx/1.11.2; \
              module load libfabric/1.13.0; \
              module load openmpi4/4.1.1; \
              module load ohpc'

alias mgnu='module purge; \
            module load gnu9/9.4.0; \
            module load ucx/1.11.2; \
            module load openmpi4/4.1.1; \
            module load netcdf/4.7.4; \
            module load netcdf-fortran/4.5.3; \
            module load phdf5/1.10.8; \
            module load hwloc; \
            module load libfabric/1.13.0'

alias mintel='module purge; \
              module load intel; \
              module load impi; \
              module load phdf5; \
              module load netcdf; \
              module load netcdf-cxx; \
              module load netcdf-fortran; \
              module load hwloc'
```

# Singularity

A máquina Egeon possui o Singularity instalado por padrão. Para utilizar containers para a compilação de programas utilizando, e.g., versões mais antigas do compilador GNU, pode-se utilizar o arquivo `ubuntu_remix_latest-gcc_4.8.5.sif`:

```
module load singularity

singularity shell -e --env DISPLAY=$DISPLAY ubuntu_remix_latest-gcc_4.8.5.sif
```

**Notas:**

Para expor outros discos dentro do container, utilize:

```
singularity shell -e --env DISPLAY=$DISPLAY \
            --bind /dados/group/user:/dados/group/user \
            --bind /home/user:/home/user \
            ubuntu_remix_latest-gcc_4.8.5.sif
```
Onde `/dados/group/user:/dados/group/user` é ponto de montagem dentro do container.

**Exemplo:**

Para montar o disco `/dados/ensemble` dentro do container, pode-se fazer: `/dados/ensemble:/dados/ensemble` ou `/dados/ensemble:/algum/diretorio`.

Observe que `/algum/diretorio` será criado dentro do container, da mesma forma como `/dados/ensemble`.

Outras imagens podem ser encontradas em https://cloud.sylabs.io/library/cfbasz/default/ubuntu_remix.

### Alterando a imagem SIF

Para criar um sandbox da imagem sif a fim de instalar outros programas, utilize a imagem base `ubuntu_remix_latest.sif`:

```
singularity build --fakeroot --sandbox ubuntu_remix_latest ./ubuntu_remix_latest.sif
```

Para abrir um shell do sandbox da imagem:

```
singularity shell --fakeroot --writable ubuntu_remix_latest
```

Para escrever uma nova imagem a partir do sandbox:

```
singularity build --fakeroot ubuntu_remix_latest-vx.y.z.sif ubuntu_remix_latest/
```

# SLURM

Algumas equivalências entre o PBSPro (XC50) e o Slurm:

| Instrução | PBSPro | Slurm |
|-----------|--------|-------|
| Listagem dos jobs | `qstat` | `squeue` |
| Submissão de um job | `qsub <script>`  | `sbatch <script>` |
| Eliminação de um job | `qdel <jobid>` | `scancel <jobid>` |
| Informações sobre os nós e partições | `apstat` | `sinfo` |

Cheat sheet de utilização do Slurm: https://slurm.schedmd.com/pdfs/summary.pdf.

# Diretórios

* `/pesq/dados/dmddados`: diretório de dados de uso comum da DIMNT (condições iniciais, de contorno etc);
* `/pesq/dados/ensemble`: diretório NetApp do ensemble;
* `/pesq/dados/das`: diretório NetApp da assimilação de dados;
* `/pesq/scripts/transicao`: diretório NetApp da transição dos modelos (DIMNT->DIPTC);
* `/pesq/share/das/dist/`: diretório para disponibilização de dados via FTP (acessar pelo navegador a partir do endereço http://ftp1.cptec.inpe.br/pesquisa/das/)