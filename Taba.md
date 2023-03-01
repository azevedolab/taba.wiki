The basic idea behind the Taba is that the determinant structural features responsible for ligand-binding affinity are already somehow imprinted in the three-dimensional structures of protein-ligand complexes ([da Silva et al., 2020](https://www.ncbi.nlm.nih.gov/pubmed/31410856)). When we consider an ensemble of crystallographic structures available at the protein data bank (PDB) ([Berman et al., 2000](https://www.ncbi.nlm.nih.gov/pubmed/10592235); [Veit-Acosta & de Azevedo, 2021](https://pubmed.ncbi.nlm.nih.gov/33568025/)), for which ligand-binding information data is available ([Wang et al., 2004](https://www.ncbi.nlm.nih.gov/pubmed/15163179); [Hu et al., 2005](https://www.ncbi.nlm.nih.gov/pubmed/15971202); [Liu et al., 2007](https://www.ncbi.nlm.nih.gov/pubmed/17145705)) we have the raw data that can be used by the program Taba to generate a target-based polynomial scoring function. To build this target-based polynomial scoring function (flowchart below), Taba reads all structures available for a biological system of interest and calculates the average distances for each type of pair of atoms. For instance, consider intermolecular Carbon-Carbon distances, where one Carbon belongs to the protein and the second is in the ligand. Taba calculates the average intermolecular distance for the Carbon-Carbon pair. Taba considers this length as the equilibrium distance for a Carbon-Carbon pair, taking an analogy with a mass-spring system. For a given structure, displacement from this equilibrium distance increases the energy of the system. 
<img src="https://azevedolab.net/resources/taba_flowchart_2019.png" title="Flowchart showing the main steps used to generate targeted-scoring functions with Taba" width="600">

<I>Flowchart showing the main steps used to generate targeted-scoring functions with Taba ([da Silva et al., 2020](https://www.ncbi.nlm.nih.gov/pubmed/31410856)).</I> 

For each pair of atoms, Taba calculates the average intermolecular distances. These distances are considered the equilibrium distance for each pair of atoms. We have an equilibrium distance for the Carbon-Carbon pair, another for the Carbon-Oxygen pair, and so on. The animated figure below shows the oscillation of a mass-spring system, displacement from the equilibrium generates a restoring force that causes the system to move on the contrary direction, in a harmonic motion.


<img src="https://azevedolab.net/resources/mass_spring_2019.gif" title=" Mass-spring system in an undamped oscillation movement">

<I>Mass-spring system in an undamped oscillation movement (the program Mathematica generated the above animation, the code is available [here](https://mathematica.stackexchange.com/questions/37207/how-to-draw-a-spring)).</I>

As we previously highlighted, to apply Taba we need to have an ensemble of crystallographic structures for which ligand-binding affinity is known. This set of structures is used to train our model. In the first round, Taba calculates the average distance for each pair of atoms. On a second round, Taba applies supervised machine learning techniques ([Bitencourt-Ferreira et al., 2021](https://pubmed.ncbi.nlm.nih.gov/31729287/); [Bitencourt-Ferreira & de Azevedo, 2019](https://pubmed.ncbi.nlm.nih.gov/31452110/)) available in Scikit-Learn ([Pedregosa et al., 2011](http://www.jmlr.org/papers/volume12/pedregosa11a/pedregosa11a.pdf)) to determine the relative weights of each type of pair of atoms. Taba considers intermolecular distances for each pair of atoms as explanatory variables. The response variable is the log of binding affinity, for instance, log(Ki), where Ki is the inhibition constant. Taba considers the following atoms from the protein structure: C, N, O, S, and P. For the ligands, Taba uses the following atoms: C, N, O, S, F, Cl, Br, I, and P.
<P>&nbsp;</P>
<B>References</B>

Berman HM, Westbrook J, Feng Z, Gilliland G, Bhat TN, Weissig H, Shindyalov IN, Bourne PE. The Protein Data Bank. Nucleic Acids Res. 2000; 28(1): 235–242.&nbsp;&nbsp;&nbsp;[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/10592235) 

Bitencourt-Ferreira G, de Azevedo WF Jr. Machine Learning to Predict Binding Affinity. Methods Mol Biol. 2019; 2053: 251–273.&nbsp;&nbsp;&nbsp;[PubMed](https://pubmed.ncbi.nlm.nih.gov/31452110/)   

Bitencourt-Ferreira G, da Silva AD, de Azevedo WF Jr. Application of Machine Learning Techniques to Predict Binding Affinity for Drug Targets. A Study of Cyclin-Dependent Kinase 2. Curr Med Chem. 2021; 28(2): 253–265.&nbsp;&nbsp;&nbsp;[PubMed](https://pubmed.ncbi.nlm.nih.gov/31729287/)

<img src="https://azevedolab.net/resources/jcc25875_cover.jpg?timestamp=1574709190557" title="Cover of the Journal of Computational Chemistry 2022; 41(1)" height="262" style="float: left; width: 200px;" class="float-left" >da Silva AD, Bitencourt-Ferreira G, de Azevedo WF Jr. Taba: A Tool to Analyze the Binding Affinity. J Comput Chem. 2020; 41(1): 69–73.&nbsp;&nbsp;&nbsp;[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/31410856)



Hu L, Benson ML, Smith RD, Lerner MG, Carlson HA. Binding MOAD (Mother Of All Databases). Proteins: Struct Funct Genet. 2005; 60(3): 333–340.&nbsp;&nbsp;&nbsp;[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/15971202)   

Liu T, Lin Y, Wen X, Jorrisen RN, Gilson MK. BindingDB: a web-accessible database of experimentally determined protein-ligand binding affinities. Nucleic Acids Res. 2007; 35 (Database issue): D198–201.&nbsp;&nbsp;&nbsp;[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/17145705)  

Pedregosa F, Varoquaux G, Gramfort A, Michel V, Thirion B, Grisel O, Blondel M, Prettenhofer P, Weiss R, Dubourg V, Verplas J, Passos A, Cournapeau D, Brucher M, Perrot M, Duchesnay E. Scikit-learn: Machine Learning in Python. J Mach Learn Res. 2011; 12: 2825–2830.&nbsp;&nbsp;&nbsp;[PDF](http://www.jmlr.org/papers/volume12/pedregosa11a/pedregosa11a.pdf)    

Veit-Acosta M, de Azevedo Junior WF. The Impact of Crystallographic Data for the Development of Machine Learning Models to Predict Protein-Ligand Binding Affinity. Curr Med Chem. 2021; 28(34): 7006–7022.&nbsp;&nbsp;&nbsp;[PubMed](https://pubmed.ncbi.nlm.nih.gov/33568025/)   

Wang R, Fang X, Lu Y, Wang S. The PDBbind Database: Collection of Binding Affinities for Protein-Ligand Complexes with Known Three-Dimensional Structures. J. Med. Chem. 2004; 47(12): 2977–2980.&nbsp;&nbsp;&nbsp;[PubMed](https://www.ncbi.nlm.nih.gov/pubmed/15163179)