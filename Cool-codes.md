*Using Prokka*

'''
for k in aquimonas.FASTA blastomonas.FASTA; do prokka $k --outdir "$k".prokka.output;echo $k;done 
'''

# This is an example for 2 fasta files, for more than 2 simply write the files afterwards (ex. blastamonas.FASTA ecoli.FASTA...; do prokka)