One of the most useful features of the ST Viewer is the ability to plot
one or several genes in real time on top of the HE tissue image. In order
to do that you must first open a dataset. The standard view
of a opened dataset should look like this: 

[[images/main.png]]

There you can see on the left the "Genes" and "Spots" panels, on
the top the tool bar with different buttons and in the middle the main
window (where the tissue image and the data is shown). 

The empty while circles represent each spot where there is no
data (genes) shown. 

To show genes you must use the "Genes" panel 

[[images/genes.png]]

The Genes panel will contain all the genes present in the dataset.

The buttons ([[images/genes_select.png]]) and ([[images/genes_deselect.png]]) will let you select and deselect all the genes.

The buttons ([[images/genes_show.png]]) and ([[images/genes_hide.png]]) will let you show and hide all the selected genes. 

The button ([[images/genes_color.png]]) will let you change the color of the selected genes.

You may also select genes individually and use right click to show/hide or change the color of individual genes.

The search box will let you search for genes by name. 

The columns in the Genes panel have different meaning:
1. "Show" will have a tick if the gene is being shown
2. "Gene" will have the gene name
3. "#Count" will have the total number of transcripts of that gene in all the spots
4. "Cut-off" will have the user given cut-off to apply for that gene. If the number of transcripts
of the gene in a spot is below the cut-off the gene will not be shown in that spot (this cut-off
can be edit manually) 
5. "Color" will have the color of gene

You may sort the genes by any of the columns which can be very convenient, for instance
to see what genes are being shown or what genes have the highest expression. 

Here we can see an example of showing two genes. Doc2g in red and Penk in green both
with an individual cut-off of 5. Note that in the spots where both genes are expressed
the color is merged. 

[[images/main_genes.png]]