**Aim**: Change which [blocks](glossary#block) to show on taxon pages and on which tab a block is showing.

**You need**:

-   A biological classification
-   Example data linked to the same taxonomic name, e.g. images, literature and description.

### Option 1: Content type Display Settings

To change how the block of a certain content type is showing on the taxon pages you need to edit the respective content type.

-   Go to Structure in the [Admin menu](glossary#admin-menu) and click on Content types.
-   Click on edit for the content type you want to change.
-   Click on the Display settings tab near the bottom of the page and check Display on species page. A new set of options appear in which you can check where the block is supposed to appear. It can either appear on its own tab or under one of the existing tabs. Select one option and save the content type.

### Option 2: Context Layout Editor

This is a slightly more complex approach.
To change which blocks are being shown on which tab of the species page, you first need to enable the Context Editor:

- Go to Structure > Tools > Context Layouts, click the switch to set it to ON, then scroll to the bottom and click Save
- Go to Structure > Context, find the tab you wish to change (for example, the overview tab is "species_overview") and click `Edit` on the right
- Click on Blocks in the left column. This will show you the current blocks available on this tab.
- Use the crosses to remove blocks and the number selectors to change their order
- To add a new block to the tab:
  - Expand one of the sections on the right by clicking on it (you'll probably want to look in the Views section)
  - Check the blocks you want to add (for example, the species description block is "View: Species Taxon Description")
  - In the middle column, click on "+ Add" in the Main Content section
- Once you've made the changes you want, click Save at the bottom of the page