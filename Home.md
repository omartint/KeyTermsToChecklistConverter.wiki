# Welcome to the KeyTermsToChecklistConverter wiki!

* **Requirements:** .NET Framework 4.5
* **Programming language:** C#

# Description 
This application is designed to convert a tab-delimited text file into an ApSIC Xbench 3.0 checklist.

# Interface fields
1. **Input file**. A 2-column tab-delimited Unicode text file. 
2. **Source Term Options** and **Target Term Options**. Selected parameters will be applied to all checklist items.
3. **Key Terms Mismatch Mode**. When enabled, the checklist item will search for all segments that contain the source temrs but do not contain the target term. However, when disabled, the item will display all segments that contain source and target terms.
4. **Category**. Xbench allows you to add categories to checklists items. In this way, you can check only a specific checklist category items when running QA.
5. **Search mode**. There are two search modes available: simple and regular expressions. By default, the selected value is simple.

# Cases of use

1. Key terms file. 
   1. Enable the **Key Terms Mismatch Mode** check box
