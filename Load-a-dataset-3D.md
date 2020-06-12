The ST viewer can load and visualize 3D datasets. A 3D dataset consists of:

- A matrix of counts in TSV (tab) format (genes as columns and spots as rows)
- A spot coordinates file (generated with the ST Spot detector or similar)
- A 3D mesh object (optional) 

The instructions to load a 3D datasets are the same as in 
[Load a dataset 2D](https://github.com/jfnavarro/st_viewer/wiki/Load-a-dataset)
with the exception that the "3D" checkbox in the "Load Dataset" window must
be checked. 

The spot coordinates file must have the following format:

        SPOT X Y Z 

Where SPOT must be the same as the one if the matrix of counts. 

The mesh object is optional but can be useful when visualizing 
whole organs. 