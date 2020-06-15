One of the most useful features of the ST Viewer is the ability to plot
the expression of one or several genes in real time on top of the HE tissue image (2D)
or without tissue image (3D). In order to do that you must first open a dataset. 

Note that the genes will only be shown if the "Show spots" box is not checked
in the "Visualization settings". Also, genes will only be shown in the spots that
are visible (show). This a new feature that enables you to show genes in a subset
of spots (for example a cluster) or all the spots. 

To show genes you must use the "Genes" panel  

[[images/genes.png]]

The Genes panel will show all the genes present in the dataset.

The buttons ([[images/genes_select.png]]) and ([[images/genes_deselect.png]]) let you select and deselect all the genes.

The buttons ([[images/genes_show.png]]) and ([[images/genes_hide.png]]) let you show and hide all the selected genes. 

The button ([[images/genes_color.png]])  let you change the color of the selected genes.

You may also select genes individually and use right click to show/hide or change the color of individual genes.

The search box let you search for genes by name. 

The columns in the Genes panel have different meaning:
1. "Show" shows a tick if the gene is being shown
2. "Gene" shows the gene name
3. "#Count" shows the total number of reads of that gene in all the spots
4. "Color" shows the color of gene

You may sort the genes by any of the columns which can be very convenient, for instance
to see what genes are being shown or what genes have the highest expression. 

You may compute colors based on expression levels and/or use different normalization
and filters (See [Visualization settings](https://github.com/jfnavarro/st_viewer/wiki/Visualization-settings))

Note that a gene or genes will only be shown on the spots that are being shown and if the pass
the filters and the visualization mode is not in "Show spots" mode (See [Visualization settings](https://github.com/jfnavarro/st_viewer/wiki/Visualization-settings)).

