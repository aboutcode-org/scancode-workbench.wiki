## Directory Tree
 
An interactive directory tree is always present on the left side of the 
application. The tree is expandable and collapsible. This allows the user to 
navigate the codebase structure. If a directory is selected, only that directory 
and its sub-files and folders will be shown in the view. Similarly, if a single 
file is selected, only information for that selected file will be shown.
 
![aboutcode-manager-codebase-view](https://github.com/nexB/aboutcode-manager/wiki/navigate-code-tree.gif)
 
## Table View
 
In the table view, the available clues detected by 
[ScanCode](https://github.com/nexB/scancode-toolkit/) are shown 
in a tabular format. A user can see provenance clues such as license and 
copyright information detected by ScanCode. A user can also see the 
file information (e.g. file type, file size, etc) and package 
information (package type, primary language of package) that was detected. The 
columns can be sorted as well as shown or hidden based on what the user’s 
preferences. Searching for specific clues (license names, copyrights, etc.) is 
also available in this view.
 
![aboutcode-manager-table-view](https://github.com/nexB/aboutcode-manager/wiki/table-view.gif)
 
## Node View
 
The node view is where a user can create components from packages or files in 
their codebase. Selecting the nodes of the tree will expand or collapse the 
code structure. The numbers next to the file name are intended to help the user 
navigate to directories with the most clues. The first number is the number of 
files contained in that directory. The second number is the number of detected 
clues from ScanCode Toolkit (for example, detected license and detected 
copyright). These numbers can help a user navigate to directories that have a 
large amount of scancode clues that were detected in proportion to files.
 
![aboutcode-manager-node-view](https://github.com/nexB/aboutcode-manager/wiki/node-view.gif)

## Chart Summary View

With the chart summary view, a user can select a node in the directory tree (i.e., a directory, folder or file) and display a horizontal bar chart listing the values identified in the scanned codebase -- that is, the clues detected by ScanCode Toolkit  -- for a number of different attributes.  The attributes are a subset of the columns displayed in the table view, and can be selected by clicking the dropdown at the top of the view.  The chart displays the full range of values for the selected directory tree node and attribute and the number of times each value occurs in the scanned codebase.

![aboutcode-manager-chart-summary](https://github.com/nexB/aboutcode-manager/wiki/aboutcode-manager-chart-summary.gif)