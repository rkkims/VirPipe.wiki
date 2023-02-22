```console
virpipe zoonotic-rank --image IMAGE --prefix PREFIX \
                      [--outdir OUTDIR] [--resume] \
                      --fasta FASTA
```

The task `zoonotic-rank` is for assessing zoonotic risk, the potential of virus to be transmitted from animals to humans. Zoonotic risk assessed onto contigs in the input `.fasta` file.

**NOTE! In the original zoonotic rank, ORF should be given along with the input `.fasta` file. As a workaround, VirPipe utilizes Prodigal for the prediction of gene coordinates, and these are considered ORFs. Admittedly, predicted ORFs are unlikely to be valid, especially in the case of less accurate nanopore-derived assemblies. Please keep it in mind and be careful when interpreting the results.**

# Used tools
[Zoonotic rank](https://github.com/Nardus/zoonotic_rank), [Prodigal](https://github.com/hyattpd/Prodigal)

# Options
`zoonotic-rank` task has no task-specific option.