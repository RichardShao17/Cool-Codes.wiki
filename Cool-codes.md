###  Using Prokka

```
for k in aquimonas.FASTA blastomonas.FASTA
do prokka $k --outdir "$k".prokka.output
echo $k
done 
```
This is an example for 2 fasta files, for more than 2 simply write the files afterwards (ex. blastamonas.FASTA ecoli.FASTA...; do prokka)


###  Checking for indels (Thanks Mick Watson)

```
conda activate snakemake
snakemake --cores 4
```
Make sure all dependencies (snakemake, prodigal, diamond) are downloaded in the snake-make environment
