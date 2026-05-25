# README template

> If you need more information about how to fill in this template, read the accompanying [guide](./guide_readme.md).
>
> This template includes writing instructions and boilerplate text that you can customize, use as-is, or completely replace with your own text. This text is indicated in {curly brackets}. Make sure you replace the placeholders with your own text.

## Projects Archive Scanner

{Include the project URL and project owner name underneath the project name if applicable.}

## Table of contents

1. Project description
2. Project setup
3. Contributing guidelines
4. Project documentation
5. Links to support resources
6. Terms of use

## Project description

### What kind of software is this?

This project stores config files used to scan for sensitive information in any set of code repositories. 

Code scanning is available through GitHub's platform, however the features are limited, [not effective](https://trufflesecurity.com/blog/anyone-can-access-deleted-and-private-repo-data-github) to perform a full scan, and based on the account subscription. 

Instead, one option is to implement a custom process using an open-source secrets scanner. 

__________________

### Who can use this app?

[...]

__________________


### Project overview

Language(s): Bash

Framework(s): N/A

Style guide(s): N/A

## Project setup

### Pre-requisites

Before using Projects Archive Scanner, install necessary pkgs:

* [PKG_NAME](https://www.python.org/downloads/)
* [...]

### Requirements

GitHub will automatically not push any tokens.

However, to commit any changes the .gitignore file must include any files that contain credentials.

If the Markdown Changelog Generator is used, it needs to include  'changelog_generator.toml' because it lists your GitHub repo's PAT (Personal Access Token). 

#### Install Projects Archive Scanner

N/A

#### Configure Projects Archive Scanner

1. .env

2. Scanner config files:

#### Run Projects Archive Scanner

1. A GitHub project workflow references the appropriate config file based on the project(s) specified

#### Troubleshoot Projects Archive Scanner

1. N/A ATT
<table>
  <tr>
   <td>
    Issue
   </td>
   <td>
    Solution
   </td>
  </tr>
  <tr>
   <td>
    {Describe the issue here}
   </td>
   <td>
    {Write solution here}
   </td>
  </tr>
  <tr>
   <td>
    {Describe the issue here}
   </td>
   <td>
    {Write solution here}
   </td>
  </tr>
  <tr>
   <td>
    {Describe the issue here}
   </td>
   <td>
    {Write solution here}
   </td>
  </tr>
</table>

### Recommendations

* When working through a smaller project such as a program or a software application, a Changelog is recommended.

Changelog entries typically follow a basic format that includes information about the code that was added to enhance a project, removed for any purpose, and modified to resolve errors.

Changelog entries are entered in the CHANGELOG file once code is committed to the main branch:

### [VERSION #] - [TIMESTAMP]

#### [ADDED || REMOVED || FIXED]

\<DESCRIPTION\>

___

### Version Control Process
I. **Create a Feature Branch**
Any code updates for a version change -- [Major].[Minor].[Patch] -- should be on a separate branch, referred to as a 'feature' branch.

Once work on the branch is completed, a pull-request can be created to merge the branch into `dev`, a staging/pre-release branch, where those changes are tested.

Once the staging branch is tested, stable code can be merged into `main` a production/release branch.

________________
##### Maintaining repos

###### Branch Naming Conventions

`<VERSION-RELEASE-#>/<FEATURE_NAME>/<CONTRIBUTOR>`

- `<VERSION-RELEASE-#>`: Refer to [SemVer](https://semver.org/) for details

- `<FEATURE_NAME>`: Descriptive title for the feature

- `<CONTRIBUTOR>`: GitHub account name, e.g., https://github.com/<NAME>

IV. **Documenting changes**

Maintaining a CHANGELOG file is always recommended for a quick overview of how the project is progressing.
1. Checkout main locally.
2. From a terminal session, run the commands to use the GitHub ChangeLog Generator.
3. Commit the CHANGELOG file to the remote branch.

`changelog-generator-md`

## Project documentation

### Standard project docs are located in the `{PROJECT_ROOT}` folder.

- README
- LICENSE
- CHANGELOG
    - Refer to the Project dependencies section of the README for more information on generating a CHANGELOG file

## Links

* [<LINK>](<URL>): <LINK_DESC>
* [...]

## Terms of use

Projects Archive Scanner is licensed under [MIT](https://commons.wikimedia.org/wiki/Template:X11)
