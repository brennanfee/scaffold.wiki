# Template Folders \ Repos

Within the folder, most root files are ignored (like readme's, dotfiles, etc.)

A root folder of _shared are files that are generated into every project, unless that project opts out.

A single file at the root called inventory.yml is a listing, with info, of the templates.

Each template entry in inventory.yml points to a folder with files to be generated into the project output.

## Inventory

Sample:

Templates:
  -  Name: <descriptive name, short>
     Description:  <Longer description for the template>
     Folder: <path to template folder>
     IncludeShared:  <true or false>, default if missing true
   - Name: ... another template ...

## Ideas

Could allow the template referring to multiple folders in order.  Files that conflict from previous folders woudl overwrite new folders.

## Template Language

Use Handlebars.

Any file with .hbs extension will be processed through handlebars.  Of course, any file without that extension will merely be copied.  The data being passed is the "context", see the ideas wiki item for the context.


  
