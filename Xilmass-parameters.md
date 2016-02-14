**Inputs files related parameters are as follows:**

`givenDBName`: full path to the FASTA file that contains the protein sequences that are cross linked.

`contaminantDBName`: full path to the FASTA file that contains contaminant protein sequences (OPTIONAL). If this information is provided, contaminant proteins are in silico digested and scored. Such contaminant derived spectra will not be included in the final identification list.

`cxDBName`: full path to the cross linked protein database with a name (and no file extension).

`mgfs`: full path to the folder that contains the mgf files (MS/MS spectra)
resultFolder: full path to the folder with the Xilmass result files for each mgf. An mgf name is written in the title of each of these Xilmass output file.




**Cross-linking experiment related parameters are as follows:**

`crossLinkerName`: A cross-linker name, currently supporting for DSS (d0/d12), BS3(d0/d4), EDC and GA. 

`isLabeled`: T: usage of a heavy labeled cross-linker; F: usage of a light labeled cross-linker; B: usage of both a heavy and light labeled cross-linker

`crossLinkedProteinTypes`: intra: intra-protein cross linking; inter: inter-protein; both: inter- and intra-protein cross linking (case insensitive)

`searcForAlsoMonoLink`: T: includes to search also for mono-linked peptides; F: excludes to search for monolinked peptides

`minLen`: minimum length of each peptide allowed in a cross linked-peptide

`maxLenCombined`: maximum total length allowed for a cross-linked peptide

`allowIntraPeptide`: T: includes to search also for intra-peptides (cross linked of the same peptides within the same protein); F: excludes to search for any intra peptide




**In silico digestion related parameters are as follows:**

`enzymeName`: enzyme name (the entire list of enzymes can be found on resources/ enzymes.txt)

`miscleavaged`: number of allowed miscleavages 

`lowerMass`: minimum mass of one tryptic peptide in order to include cross-linked peptide combinations

`higherMass`: maximum mass of one tryptic peptide in order to include cross-linked peptide combinations




**Peptide modifications related parameters are as follows:**

`fixedModification`: list of fixed PTM names. Each PTM must be introduced via semi-colon (case insensitive)

`variableModification`: list of variable PTM names. Each PTM must be introduced via semi-colon (case insensitive)

`maxModsPerPeptide`: number of maximum allowed variable modifications per peptide. 




**Mass spectra related parameters are as following:**

`fragMode`: Fragmentation modes are as follows: HCD (b and y ions also a2); CID (b and y ions), ETD (c and z ions). 

`ms1Err`: precursor mass tolerance (either PPM or Dalton)

`isMS1PPM`: precursor mass tolerance in either T: PPM or F: Dalton

`ms2Err`: fragment mass tolerance (in Dalton)




**Spectrum processing related parameters are as follows:**

`massWindow`: mass value to divide spectrum into windows during scoring	

`minimumFiltedPeaksNumberForEachWindow`: minimum number of filtered peaks per mass window during scoring - Inclusive (Default=2)

`maximumFiltedPeaksNumberForEachWindow`: Set maximum number of filtered peaks per mass window during scoring - Inclusive(Default=16)




**Multi-threading and validation related parameters are as follows:**

`threadNumbers`: number of cores for multithreading 

