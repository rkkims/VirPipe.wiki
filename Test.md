To test if virpipe is installed successfully, you can do test run with test input attached in test/ folder.

```console
cd test/
virpipe --image virpipe --prefix virpipe_test --platform nanopore --fastq test.fastq
```

If installation was successful, It will generate qc report under `virpipe_test/qc` folder.

```console
cd virpipe_test/qc
ls
```
