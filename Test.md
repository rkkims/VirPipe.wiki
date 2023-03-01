To test if virpipe is installed successfully, you can do a test run with test input attached in test/ folder.

```console
cd test/
virpipe qc --image virpipe --prefix virpipe_test --platform nanopore --fastq test.fastq
```

If the installation were successful, It would generate a qc report under `virpipe_test/qc` folder.

```console
cd virpipe_test/qc
ls
```
