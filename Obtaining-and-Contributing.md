We offer multiple ways to get either the code, or direct binary packages for GW2.NET. However you should note, that everything except version control (source code) and NuGet(binaries) has to be taken with a grain of salt, since you are not getting any automatic updates.

## Getting the Library

### Source Code Package
We only recommend this method if you are really uncomfortable with a Version control system. Simply navigate to the Source Code tab, click the link for the latest revision, then click the download link.

### Binary Package
The same as above applies here. Use this method if you are uncomfortable with a version control system or code packages. Simply navigate the downloads tab and download the latest version.

### Using Git
Since migrating from Team Foundation Server to Git, getting the code has never been easier! Simply run your preferred Git tool and clone the repository from the following URL:

```https://github.com/Ruhrpottpatriot/gw2dotnet.git```

If you are new to git you should first read this [excellent starter tutorial](https://rogerdudler.github.io/git-guide/), then clone the repository in a way you desire.

### Build the Code
* Navigate to the folder where you downloaded the source code.
* Navigate to the "GW2.NET" directory, or the directory of the branch you want to build.
* Open GW2.NET.sln.
* Press Ctrl-Shift-B (or use the Build menu) to build the solution.
* The assemblies will be generated in the "bin" directory under the root folder.


## Contributing
We don't accept any direct pushes into the repository, but if you want to contribute you can always [fork](https://help.github.com/articles/fork-a-repo/) the repository and submit pull requests to us. We are open source for a reason and would like to see your suggestions!
