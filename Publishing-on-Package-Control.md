# Best practices
[Package Control documentation for package developers](https://packagecontrol.io/docs#Package_Developers)

## Publishing
Each tag of the repo is published through PC. It is therefore safe to develop as usual towards the Github repo, and then upload some tags when you're ready to publish the updates.

## Local versions
Use a [portable version of Sublime Text](https://www.sublimetext.com/3) to install specific versions of the package before publishing them. The plugin can be packaged for installation using the [Create Package command](https://packagecontrol.io/docs/creating_package_files). Copy the *.sublime-package* file into the *Installed Packages* directory to install it.

## Importing the Plugin's Python modules
The plugin will be placed in another layer of scope based on the plugin name that is chosen in PC. Make sure to use a plugin name with Python-importable characters (`[a-zA-Z_]` works without a hassle). E.g. if the plugin is called *word_highlighter* and it has python modules in the root folder, then the modules can be imported using `import word_highlighter.module_name`.

## Accessing resources in plugin
Since the plugin is packaged in a *.sublime-package* file, its resources cannot be read as regular files. The package file is really a .zip-file and could be read by unzipping it - but then you would have to know if the plugin is installed as a *.sublime-package* file or as an extracted resource.

Instead, we can use the [`sublime.load_resource`](https://www.sublimetext.com/docs/3/api_reference.html#sublime) function, which returns the content of the file. However, this means that we will not get the meta-data of the file (for example the modification date).