# SYstems Genetic Network AnaLysis (SYGNAL) pipeline

We developed the transcription factor (TF)-target gene database and the Systems Genetics Network Analysis (SYGNAL) pipeline to decipher transcriptional regulatory networks from multi-omic and clinical patient data. SYGNAL is widely applicable for integrating genomic and transcriptomic measurements from other human cohorts and also mouse studies. We provide a lot of details about applying the SYGNAL pipeline to glioblastoma multiforme (GBM) in our recent paper [Plaisier et al., 2016](http://www.cell.com/cell-systems/abstract/S2405-4712(16)30189-2) with a lot of details in the [supplementary information](http://www.cell.com/cms/attachment/2078686786/2071112910/mmc1.pdf).

# Outline
1. [Installation](https://github.com/cplaisier/sygnal/wiki/Installation)
    * Dependencies
        - Python
        - R
        - Stand alone programs
    * Installing SYGNAL
2. [Preparing for SYGNAL run](https://github.com/cplaisier/sygnal/wiki/Preparing-for-SYGNAL-run)
    * Overview of SYGNAL method
    * Directory structure for running cMonkey<sub>2</sub> and SYGNAL
    * Running cMonkey<sub>2</sub>
    * Overlaying SYGNAL on alternative clustering methods
3. [Running SYGNAL](https://github.com/cplaisier/sygnal/wiki/Running-SYGNAL)
    * Command line parameters
    * Input files
        - sygnal_config.json
        - cMonkey<sub>2</sub> output database
        - User supplied cMonkey<sub>2</sub> expression matrix
        - Complete user supplied expression matrix
        - Gene ID thesaurus
        - TF-target gene regulatory interactions
        - TF family information
        - miRNA-target gene regulatory interactions
        - Promoter and 3' UTR sequences for organism of study
        - Background sequence information for motif callers
    * Typical run of SYGNAL
    * Typical output from running SYGNAL
4. Results from SYGNAL
    * `output` directory
    * postProcessed_<yourRun>.csv
5. Troubleshooting