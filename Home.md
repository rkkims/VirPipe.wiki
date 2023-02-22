VirPipe is a virus sequence detection pipeline supporting Nanopore, and Illumina reads. The pipeline consists of three main analyses: Reference mapping, Taxonomic classification, and De novo assembly.
The intended purpose of this program is to enable users to produce ready-made pipelines via a user-friendly interface.

VirPipe's features are as follows:
1. Nanopore Sequencing input supported &mdash; In light of the current trend that Nanopore Sequencing gains more popularity in the field of virus detection and discovery, VirPipe can analyze Nanopore data as well as Illumina paired-end data.
2. Easy customization &mdash; By giving some options, steps in a pipeline can be skipped or behave differently. Furthermore, the databases used for each analysis can be easily replaced.
3. Handy and fast installation &mdash; Employing [Docker](https://www.docker.com) container technologies, VirPipe and its component programs can be installed in handy without the concern of program conflicts.

Internally, a Python script wraps around [Nextflow](https://www.nextflow.io) scripts and executes them by forwarding some program arguments. Such a structure could integrate Nextflow's useful functionalities, such as automatic parallel execution and Python's flexibility. This can be beneficial for users who are unskilled at handling Linux environments and programming. In this regard, you can directly execute the contained Nextflow script if you are an advanced user.