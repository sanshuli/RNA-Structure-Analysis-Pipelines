# RNA-Structure-Analysis-Pipelines
README
Overview
Noncoding RNAs (ncRNAs) are key players in numerous biological processes, often relying on intricate secondary structures to fulfill their regulatory roles. Such ncRNAs are commonly referred to as structured ncRNAs. Despite their importance, a user-friendly tool that enables rapid prediction, evaluation, visualization, and aesthetic rendering of RNA secondary structures from a set of sequences with only a few clicks remains a notable gap. Furthermore, a straightforward solution for predicting and visualizing interactions between structured RNAs and their flanking regulatory regions—specifically those involving more than eight consecutive base pairings, a biologically important interaction type—is also lacking.
Why This Project Is Useful
To address these gaps, we developed two complementary pipelines. The CM-R2R-Rscape pipeline combines CMfinder, R2R, and R-scape to provide a comprehensive workflow for structure prediction, quality assessment, and graphical visualization. The RNA-interaction-gt-8bp pipeline employs a dynamic programming algorithm to detect pairings between structured ncRNAs and adjacent regulatory elements (e.g., terminators, RBS, and splicing sites). Both pipelines are encapsulated in a local Shiny web application, offering an intuitive interface for performing analyses, visualizing results, and exporting publication-ready figures.
What the Project Does
The CM-R2R-Rscape pipeline predicts, evaluates, visualizes, and generates aesthetic RNA secondary structures from a set of conserved RNA sequences.
The RNA-interaction-gt-8bp pipeline predicts and visualizes interactions between structured RNAs and their flanking regulatory regions.
Getting Started
This pipeline integrates three established tools: CMfinder [5] for structure prediction, R2R [25] for structure visualization, and R-scape [44] for covariation analysis of base-pairing signals within stems. These algorithms need to be installed before using the two pipelines.
Development of the CM-R2R-Rscape Pipeline for RNA Structure Prediction and Quality Evaluation
The workflow comprises three sequential steps, each implemented as a standalone Perl script:
1.mksys-cmfinder-step1.pl invokes CMfinder to predict RNA secondary structures from input sequence alignments provided in Stockholm format (.sto files).
2.R2R-from-no-step2.pl uses R2R to render the predicted structures as publication-quality PDF illustrations.
3.mksys-rscape-step3.pl employs R-scape to evaluate the covariation significance of each base pair, thereby assessing whether a given pair exhibits statistically meaningful compensatory mutations.
These three scripts are orchestrated in a linear workflow by the R script run_pipeline_cmfinder.R, which manages execution and organizes output files into designated directories. To facilitate user accessibility, we additionally developed app_cmfinder.R, a Shiny application that provides a web-based graphical interface for running the pipeline, managing inputs, and viewing or downloading results.
For deployment on a Linux system (such as Red Hat Enterprise Linux), the following files must be placed in the current working directory: app_cmfinder.R, run_pipeline_cmfinder.R, mksys-cmfinder-step1.pl, R2R-from-no-dot-step2.pl, and mksys-rscape-step3.pl (provided as Supplementary_file_2). The Shiny environment is activated via the command conda activate shiny_env. The application is then launched with the command:
bash
R -e "shiny::runApp('app_cmfinder.R', host='10.8.22.10', port=3269)"
Users can access the pipeline by navigating to http://10.8.22.10:3269 (within a local network).
The web interface of the CM-R2R-Rscape pipeline includes the following functionalities (S1A Fig in Supplementary_file_1):
1.Input Sequence button for uploading input files in FASTA format, each containing at least three unique sequences likely to exhibit nucleotide variation and to form a conserved RNA structure; the interface also provides an option to delete unrelated files in the current working directory.
2.Pipeline Control button to execute run_pipeline_cmfinder.R, which sequentially runs the three Perl scripts and organizes outputs into structured subdirectories.
3.OUTPUT1 and OUTPUT2 buttons to view and download result files, including PDF images of predicted RNA secondary structures, Stockholm-format files for the predicted RNA structures, and R-scape covariation data.

Development of the RNA-Interacting-gt-8bp Pipeline for Predicting Long RNA–RNA Interactions
To investigate interactions between an RNA motif and its neighboring regulatory regions—such as ribosome binding sites (RBS), Rho-independent terminators, or RNA processing sites—we developed a second pipeline, RNA-Interacting-gt-8bp (S1 Fig). This tool is specifically designed to identify contiguous base-pairing interactions of more than eight consecutive pairs, a criterion informed by our prior observations in riboswitches (e.g., the yjdF and TPP riboswitches), where aptamer–expression platform interactions frequently involve extended complementary stretches.
The search algorithm is based on dynamic programming (DP), a computational technique that solves complex problems by decomposing them into simpler subproblems, solving each once, and storing the results to avoid redundant computation. For the identification of long complementary regions, we employed a bottom-up DP approach that builds a matrix starting from the smallest single base-pair and iteratively extends to longer alignments.
The pipeline comprises four sequential Perl scripts (S1 Fig):
1.pairing-gt-8-step1.pl and pairing-gt-8-step2-full.pl jointly identify continuous base-pairing regions of more than eight pairs using the DP approach, and subsequently merge overlapping regions to reconstruct full-length interaction segments (S2 Fig in Supplementary_file_1).
2.Make-sto-for-inter-step3.pl organizes the RNA motif and its interacting flanking sequences into a complete sequence representation and outputs the results in Stockholm format.
3.R2R-for-inter-step4.pl uses R2R to generate a secondary structure diagram illustrating both the motif and its interacting partners.

These four steps are coordinated by the R script RNA_interacting_pipeline.R, which also manages output file organization. The companion Shiny application app_RNA_interacting.R provides a web interface for running the pipeline and interacting with the results.
The web interface (Fig 3) includes an Upload Files button for submitting three required input files:
1.Upstream sequences together with the motif sequence (Seq12.fa)
2.The motif sequence together with downstream sequences (Seq23.fa)
3.The Stockholm file of the RNA motif
Uploaded files are copied to the current working directory on the RHEL system. A Run Pipeline button executes RNA_interacting_pipeline.R, which sequentially runs the four Perl scripts and organizes outputs into designated directories. The resulting PDF files are displayed in the right panel for on-screen viewing and are available for printing or downloading. Interacting regions are annotated with paired labels (e.g., pk_1 for pseudoknot 1) to clearly indicate complementary segments.
For deployment, the following files must be placed in the working directory: app_RNA_interacting.R, RNA_interacting_pipeline.R, pairing-gt-8-step1.pl, pairing-gt-8-step2-full.pl, make-sto-for-inter-step3.pl, and r2r-for-inter-step4.pl (Supplementary_file_2). The Shiny environment is activated with conda activate shiny_env, and the application is launched using:
bash
R -e "shiny::runApp('app_RNA_interacting.R', host='10.8.22.10', port=3267)"
Users can then access the pipeline at http://10.8.22.10:3267 (within a local network).
Where Users Can Get Help
Users who need help can send requests to sanshuli@hqu.edu.cn.
Who Maintains and Contributes to the Project
Sanshu Li and his lab members maintain and contribute to the project.
License
The entire package is distributed freely but without any warranty whatsoever under the GNU General Public License. For details, see http://www.gnu.org/licenses
