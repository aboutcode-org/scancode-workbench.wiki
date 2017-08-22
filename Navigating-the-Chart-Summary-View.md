# Navigation in the Chart Summary View
## Display the view

Once you have an AboutCode Manager SQLite file loaded into AboutCode Manager, displaying the Chart Summary View is easy:

1.  Select a node in the Tree View on the left.
2.  Click the chart icon in the sidebar or open the `View` menu and select `Chart Summary View` (keyboard shortcut: <kbd>Ctrl+Shift+D</kbd> or <kbd>&#8984;+Shift+D</kbd>).

## Select an attribute

Use the dropdown at the top of the view to select the attribute you want to examine (e.g., `Copyright Statements`, `Copyright Authors`, `License Key`).  These attributes comprise a subset of the columns displayed in the Table View.

When you select an attribute, the Chart Summary View will automatically refresh to display a horizontal bar chart showing -- in descending order of frequency -- each value identified in the scanned codebase for the selected attribute and the number of times it occurs in the codebase.  You can also see the value for a particular entry in the bar chart in a tooltip that appears when you move your cursor over the text on the left or the bar on the right.

![aboutcode-manager-bar-chart-tooltip](https://github.com/nexB/aboutcode-manager/wiki/bar-chart-tooltip-01.png)
