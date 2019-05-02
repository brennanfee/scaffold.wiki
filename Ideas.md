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
``` bash
    scaffold config template-path-type git
    scaffold config template-path https://github.com/some/repo.git
```

## Prompts

During execution we prompt for information from the user.  The questions asked are:

Which template?  : multiple choice, from the list of templates read from the template repo

Your Project name (repo name or folder name)   :  Defaults to the folder they passed on the init command.

Project description:

Is this project an NPM package?  :  ? Only asked if project outputs a package.json?

?Source repository  :  [Github, Bitbucket, GitLab, Code Commit] ? Pick one

Author's Name :  <read from the repository if possible>

Author's Email : <read form the repository if possible>

Github username or organization : <if github>

Which License do you want to use?  :  From a list, add "Proprietary\Closed Source" (instead of unlicensed which is ambigous)


## Template contexts

The template (through handlebars) can use the following structure which we will provide:

``` javascript
{
  destinationPath: <full path to output folder>
  projectName:
  projectDescription:
  repository:
  repoUrl:
  repoHomepageUrl:
  repoBugsUrl:
  repoGitUrl:
  author
  authorMarkdownLink
  authorName
  authorEmail
  authorUrl
  copyrightYear
  year
  license
}
```

Should we allow a template to opt-in to have the context written out to a json or yml file?  Might be useful for stuff after?

### Extras I currently ask for in reveal js scaffold

Maybe allow each template to add questions by including a questions.yml file within the template folder?  This file would not be generated to output.

* revealVersion
* presentationTitle
* presentationDescription
* revealTheme

## Language Support

Obviously, from the outset Node\NPM is supported.  Would like to be able to support Python and C# projects (.NET core 2+) as well.  Ruby?

Language support comes in the manner of the template being able to list dependencies or other actions to be taken other than simply putting files in place.  For python, creating a virtualenv perhaps?  Doing a pip install?  For C# a nuget restore?  Explore each language and consider what needs to be done other than simply copying files in place.

Even for NPM... should we support things like running "create react app" or using the vue-cli?  I'm not so sure that's a good idea.  But look into it.

## Gitignore

Perhaps allow the template to give a list of gitignore templates to initialize the gitignore file for the project.  The gitignore templates would be referenes to gitignore.io templates.  We would then use gitignore.cli during project paving to initialize the gitignore file (add a "custom" section at the end).

## Generator?

Maybe a "scaffold run" command or a "scaffold add" command to add another file in.  Inside the template folder a _generators folder with sub-folders for different generators.  Inside each one a questions.yml and then files to be generated out?
