One of the main features of the ST Viewer is the possibility to select spots and
store the selections to later do analysis with them. In order to be able to select
a spot there must be data (genes) shown in it. Once a selection is made and stored
all the genes present in the spots will be included. There are three different ways
to select:

1. **Manual selection**
    * Rubber-band selection
        - First enable the selection mode by clicking on ([[images/selection_button.png]])
        - Now you can use the left click (keep it pressed and then release) to create rectangles where all the spots inside it will be selected
    * Lasso selection
        - First enable the selection mode by clicking ([[images/selection_button.png]])
        - Enable the lasso selection mode by clicking ([[images/selection_lasso.png]])
        - Now you can use the left click (keep it pressed and then release) to create any shape where all the spots inside it will be selected

2. **Genes names selection**
    - Click on the gene-search button ([[images/gene_search.png]]) in the main view
    - Write a regular expression or a gene/s name in the search box and click OK
    - All the spots where the gene/s given are expressed will be selected

3. **Selection trough spots classification window**
    - Click on the spots classification button ([[images/spot_classification_button.png]]) in the main view
    - Perform the spot classification with the desired settings
    - Use the scatter plot to select spots with a lasso selection tool (using the mouse's right click)

An important feature is that selections made can be aggregated and/or subtracted. To aggregate selection simply keep CMD + SHIFT pressed and to subtract selections keep CMD + SHIFT + CTRL pressed. 

Once a selection is made you can store it (Selections view) clicking on ([[images/store_selection.png]]) button in the main view. 

Here is an example of how it would look when some spots have been selected:

[[images/main_view_selection.png]]