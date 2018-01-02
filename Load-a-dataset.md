You need to load a ST (Spatial Transcriptomics) dataset into the ST Viewer
in order to interact with it. A ST dataset consist of: 

- A matrix of counts in TSV format (generated with the ST Pipeline)
- A HE image of the tissue in JPG format
- A 3x3 alignment matrix (generated with the ST Spot detector)*
- A spot coordinates file (generated with the ST Spot detector)**


* Note that the alignment file is not needed if the HE image is cropped to
the boundaries of the array

** Note that the spot coordinates file is not needed if you are not interested
in visualizing only the spots under the tissue with their correct position

You can load/remove/open datasets in the ST Viewer trough the "Datasets" windows. 
To display the "Datasets" window:

1. Click on the tab "Views"
2. Click on the tab "Datasets" 

You should see a windows like this: 

[[images/datasets_view.png]]

In order to load a dataset click on the icon with the down arrow ([[images/down_arrow.png]])

The following window will display:

[[images/datasets_load.png]]

Here you need to type a name for the dataset and load the required
HE image and TSV matrix of counts. 