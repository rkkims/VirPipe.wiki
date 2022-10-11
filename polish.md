```console
virpipe polish --prefix (String) --x (Path) --reads (Path) [--tool (racon|medaka)]
```
- input: FASTA file containing contigs
- output: FASTA file containing polished contigs

# Employed tools
[Racon](https://github.com/fenderglass/Flye), [Medaka](https://github.com/voutcn/megahit)

# Options

- `--tool`, `-t`: (choices: racon, medaka)
- `--reads`: (Path)