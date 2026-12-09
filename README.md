Description of the ACTD Toolbox
The toolbox folders are organized as follows.
\A0-Cancer-Types\
Contains 33 tissue-specific, genome-scale metabolic models, each with a cancer (CA) and a healthy (HT) version.
\A0-Report\
Stores the computational results.
\Biomarker-Identification\
Contains the driver program that performs parsimonious multi-objective metabolite flow variability analysis to identify metabolic alterations:
•	CBM04-CABL-pFVA-UFD-Diff-Expression-pValue-Mean-TCGA.gms
\Target-Discovery\
Contains the driver programs that identify anticancer targets:
•	Single targets: CBM06-1P1G-CABL-pFBA-UFD-Norm-EnzBased-NCF-Case1.gms
•	Dual-target combinations: CBM06-1P2G-TRPB-Norm-RegEnzMet-ImplicitSet-Case3.gms
•	Triple-target combinations: CBM06-1P3G-TRPB-Norm-Reg-EnzMetRxn-ImplicitSet-Case4.gms
User's Guide: Biomarker Identification
Program: CBM04-CABL-pFVA-UFD-Diff-Expression-pValue-Mean-TCGA.gms
This program performs parsimonious multi-objective metabolite flow variability analysis for the ACTD toolbox.
Step 1. Select a model from \A0-Cancer-Types\.
Set the model name at the top of the program. In this example, the model is bladder cancer (BL, BLCA), built from TCGA data with the CORDA algorithm.
Step 2. Check the paths and defaults.
•	The model path is A0-Cancer-Types, and results are written to C:\ACTD-ToolBox\A0-Report.
•	modelName3 is LeakyFree by default, but you can supply your own.
•	User_Medium is the culture medium you provide (here, DMEM).
Step 3. Set the exchange constraints.
•	No_uptake = 2
•	No_secretion = 1
•	No_DM_sink = 1
•	No_uptake_demand = 1
User's Guide: Single-Target Discovery
Program: CBM06-1P1G-CABL-pFBA-UFD-Norm-EnzBased-NCF-Case1.gms
Step 1. Select a model from \A0-Cancer-Types\.
Use the same naming scheme as in the biomarker program (BL, BLCA, TCGA, CORDA).
Step 2. Set the analysis options.
•	Set the medium (User_Medium = DMEM) and the objective-function index (No_index_sumZ). The allowed values are 1, 21, 22, 23, 24, 41 and 42. Here the value is 41.
•	Set No_flag_sumZ = 0 and No_strategy = 2.
•	Set the exchange constraints as above.
Step 3. Select the regulatory action for each candidate biocompound.
Use No_UPDownKO_min and No_UPDownKO_max to define the range of actions: 1 = up-regulation, 2 = down-regulation, 3 = knockout (KO). Here the range is 1–3, so all three actions are tested.
Step 4. Provide the required include files.
The program needs these input files from the model folder:
•	Model, GPR model and reaction weights (A1)
•	Fuzzy multi-objective settings (A2)
•	Flux bounds and uptake subset (A3)
•	Biocompound definitions (A4)
•	Default candidate enzyme, metabolite and reaction sets (A5)
•	Species biocompound choke points (A9)
Step 5. Define the optional user sets.
•	excluded_candidate_Enz_g1: additional enzymes to exclude from the candidate set
•	excluded_candidate_Enz: enzymes to exclude from the candidate set
•	print_BioComp: biocompounds whose results are printed
•	print_rxn: reactions whose fluxes are printed
Output file names are generated automatically from the model name, objective index, strategy, medium and run label (Enz_G1 = 'run1').


