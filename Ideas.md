# Ideas

## Config

Config file exists in ~/.config/scaffold/config.yml -> or js or whatever

Config items:

* Template path type (local folder, git repo)
* Path to folder\git repo

If a git repo, we will pull the repo into ~/.config/scaffold/templates and manage it there.  (Command "scaffold update" will re-pull the repo).

## Commands

scaffold init <folder-name>  :  Initiates the project creation process, folder name is the destination folder
scaffold list  :  Lists the available templates
scaffold update  :  If the config points to a git repo, re-pulls the repo
scaffold config  :  Used to update the config items
    scaffold config template-path-type git
    scaffold config template-path https://github.com/some/repo.git

## Prompts

## Template contexts

