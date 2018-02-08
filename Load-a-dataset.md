You need to load a ST (Spatial Transcriptomics) dataset into the ST Viewer
in order to interact with it. A ST dataset consist of: 

- A matrix of counts in TSV format (generated with the ST Pipeline)
- A HE image of the tissue in JPG format
- A 3x3 alignment matrix (generated with the ST Spot detector)*
- A spot coordinates file (generated with the ST Spot detector)**

Note that the alignment file is not needed if the HE image is cropped to
the boundaries of the array (*)

Note that the spot coordinates file is not needed if you are not interested
in visualizing only the spots under the tissue with their correct position (**)

You can load/remove/open datasets in the ST Viewer trough the "Datasets" view. 
To show the "Datasets" view:

1. Click on the tab "Views"
2. Click on the tab "Datasets" 

You should see a window like this: 

[[images/datasets_view.png]]

In order to load a dataset click on the icon with the arrow pointing down ([[images/down_arrow.png]])

The following window will show:

[[images/datasets_load.png]]

Here you need to type a name for the dataset and load the required
HE image (Main Image) and TSV matrix of counts (ST Data File).
You can optionally type in information such as "Species", "Tissue"
and "Comments". You can also load a 3x3 alignment matrix compatible
with the output format of the ST Spot detector. The alignment matrix
file should look like this:

a11 a12 a13 a21 a22 a23 a31 a32 a33

You can also load a file with the spot coordinates compatible
with the output of the ST Spot Detector. The file should look like this:

orig_x orig_y new_x new_y pixel_x pixel_y

Finally, you can also load spike-ins or size factors for each spot
that will be used to normalize the counts of each spot prior visualization. 
Both files should look like this:

XxY 0.2

XxY 0.5

...

Where XxY corresponds to the spot and 0.x corresponds to the factor or spike-in. 

In order to facilitate the loading of datasets, you can use two options:
* Open Folder
* Load Meta File

*Open Folder* will let you choose a folder (the ST datasets files should be inside the folder) 
and then the ST Viewer will try to automatically load all the files. You may also
include a file in the folder called "info.json" that can contain certain information. The file
should look like this: 
```
{
	"name": "test",
	"tissue": "test_tissue",
	"species": "test_species",
	"comments": "test_comments"
}
```
*Load Meta* File will let you choose a JSON file containing all the necessary
information to load a dataset. The file should look like this:
```
{
        "name": "test",
        "tissue": "test_tissue",
        "species": "test_species",
        "comments": "test_comments",
	"data": "/Users/josefernandeznavarro/test_dataset/stdata.tsv",
	"image": "/Users/josefernandeznavarro/test_dataset/image.jpg",
	"aligment": "/Users/josefernandeznavarro/test_dataset/alignment.txt",
	"coordinates": "",
	"spike_ins": "",
	"size_factors": ""
}
```
We recommend to create a meta-file for each dataset for easy loading. 

Once the necessary files of the dataset are loaded you can click "Ok" and if
all the files are correct and nothing is missing the dataset will now be visible
in the "Dataset" view. 

[[images/datasets_view2.png]]