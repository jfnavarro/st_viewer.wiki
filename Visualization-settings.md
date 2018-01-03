The visual settings panel allows to chose how the data is plotted. 

[[images/visual_settings.png]]

Once genes are selected to be shown the way the data is presented 
in the main view depends on the configuration defined in the visual settings. 

1. The **Normalization** controls allow to normalize the data
    * None: The data is not normalized
    * TPM: The expression of a gene in a spot is normalized by the total number of transcripts in that spot and multiplied by 10e6 
    * REL: The expression of a gene in a spot is normalized by the total number of transcripts in that spot
    * DESeq2: The expression of a gene in a spot is normalized using the DESeq2's size factors method based on the geometric means
    * SCRAN: The expression of a gene in a spot is normalized using the Scran's deconvolution method 

Note that only the genes that are selected and shown and their respective spots will be used for the normalization. 
Here you can also enable/disable the spike-ins and size factors (if provided when importing the dataset). 
There should be one spike-in/size-factor for each spot and the expression of each gene in each spot will be
divided by the factor. 

