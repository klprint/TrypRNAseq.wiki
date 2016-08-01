# Project Roadmap
This page will summarize future features of TrypRNAseq. Feel free to submit your ideas!

## Planned features
The order does not reflect priorities, the following is a loose collection.

- **Bugfix** Stop cutadapt if adapter fast file is empty
- **Check for each step, whether previous step worked properly**
- Auto detect to be processed files
- Accept read files which are mixed gzipped and uncompressed
- Summarize all generated log-files
- Remove/Compress intermediate files to save up space
  - Let the user decide which files to keep and which to remove
- If wished, pipe read counts into a R script for analysis
- Adapter analysis (what generated the overrepresented sequence?), using BLAST
- Check for enough storage previous to start of the pipeline
  - Need some estimation of the needed space, depending on raw-read files
- Process more files than threads the computer can handle with parallel cutadapt by batch-wise processing
- Quality process the reads by removing reads with low sequencing score