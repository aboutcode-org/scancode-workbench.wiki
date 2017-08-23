## Display the view

![aboutcode-manager-chart-summary](https://github.com/nexB/aboutcode-manager/wiki/aboutcode-manager-chart-summary.gif)

Once you have a SQLite file loaded into AboutCode Manager, displaying the Chart 
Summary View is easy:

1.  Select a file or directory in the Tree View on the left.
2.  Click the chart icon in the sidebar or open the `View` menu and select 
`Chart Summary View` (keyboard shortcut: <kbd>Ctrl+Shift+D</kbd> or 
<kbd>&#8984;+Shift+D</kbd>).

## Select an attribute

Use the dropdown at the top of the view to select the attribute you want to 
examine (e.g., `Copyright Statements`, `License Key`).  These attribute values 
are detected from ScanCode, and can also be viewed in the Table View.

When you select an attribute, the Chart Summary View will automatically refresh 
to display a horizontal bar chart showing -- in descending order of frequency -- 
each value identified in the scanned codebase for the selected attribute and the 
number of times it occurs in the codebase.  You can also see the value for a 
particular entry in the bar chart in a tooltip that appears when you move your 
cursor over the text on the left or the bar on the right. 

## Filter Chart Summary

![aboutcode-manager-chart-summary-filtering](https://github.com/nexB/aboutcode-manager/wiki/aboutcode-manager-chart-summary-filter.gif)

You can further filter the summary results by choosing a specific directory or 
file in the Tree View. The chart will then only show results for that selected 
directory or file.