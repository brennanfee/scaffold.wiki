# Template Folders \ Repos

Within the folder, most root files are ignored (like readme's, dotfiles, etc.)

A root folder of _shared are files that are generated into every project, unless that project opts out.

A single file at the root called inventory.yml is a listing, with info, of the templates.

Each template entry in inventory.yml points to a folder with files to be generated into the project output.

## Inventory

Sample:
``` yaml
Templates:
  -  Name: <descriptive name, short>
     Description:  <Longer description for the template>
     Folder: <path to template folder>
     IncludeShared:  <true or false>, default if missing true
   - Name: ... another template ...
```

## Ideas

### Source folders

Could allow the template to refer to multiple source folders in order.  Files that conflict from previous folders would overwrite new folders.  Would make sharing files easier.  Maybe this woudl be how _shared works, no other special processing for it.  It's just a folder they add to their list?

### NPM integration

Tighter NPM support... the template could list the NPM packages to be pre-installed (both dev and "regular").  Could pin version but could also just list the name so that new projects always get the "latest" packages.  Ideal for things like prettier, eslint, etc.

## Template's Template Language

Use Handlebars.

Any file with .hbs extension will be processed through handlebars.  Of course, any file without that extension will merely be copied.  The data being passed is the "context", see the ideas wiki item for the context.
