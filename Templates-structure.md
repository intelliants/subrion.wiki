Subrion CMS utilizes Smarty template engine. Smarty ideally fits for separating application logic and presentation.  
Subrion templates are based on overrides. You can find all templates that are used on front-end in this folder: `[root]/templates/common`

## Naming conventions

### Template folder

Subrion template *.tpl files should be kept in a separate folder. Folder name contains lowercase Latin letters and underscores only. Examples:

```
simpla_autos
publish_it
segin
locality
```

### Template files

Template file names should only contain Latin letters, digits, and dash. You should not use underscores, slashes, etc. in template filenames. Only `.tpl` file extension is allowed for template files. Examples:

:x: *Incorrect:*
`view_account.tpl`

:white_check_mark: *Correct:*
`view-account.tpl`