# 00-start-here

Welcome to the first step in this laboratory edition’s computational pipeline. In this stage, we establish the eXist-db application framework we’ll use to build the edition using a shell script. After creating these core files in our new working repository, we build, install, and launch the application to test it. Next, we’ll create the remote and push the code we’ve generated to GitHub, adding a _.gitignore_ file to exclude certain files from tracking.

## Resources required

- [eXist-db](http://exist-db.org/exist/apps/homepage/index.html)
- Bash shell
- [Apache Ant](https://ant.apache.org/)
- [eXistentializer](https://github.com/Pittsburgh-NEH-Institute/eXistentializer)
- Git
- GitHub account
- [Visual Studio Code (VSCode)](https://code.visualstudio.com/)

## Tutorials you might need

We assume you know how to use the command line, including Git on the command line, and have some prior experience with these tools. If you don’t, don’t panic! The level of experience required by this course is beginner friendly. The tutorials below offer exactly the skills we will use, repeat, and practice throughout the development of the laboratory edition.

- [Command line resources](https://pittsburgh-neh-institute.github.io/Institute-Materials-2017/schedule/week_1/command_resources.html)
- [Guide to Git Shell: Git and GitHub at command line](https://newtfire.org/courses/tutorials/explainGitShell.html)

## Notes about eXist-db setup

When setting up eXist-db locally, we recommend configuring it to require no password for the admin account and to accept the default Jetty ports (8080 and 8443). If you choose to change these options, you will need to edit the _.existdb.json_ file (created by the eXistentializer) accordingly.

This no-password recommendation is only for the local machine where you develop your application. An instance of eXist-db used for publication is hosted on a public server, and thus requires security beyond the scope of this initial setup. If you are setting up eXist-db on a public server, at a minimum always use a secure admin password.

## Getting started

Where do we even start? You, a researcher, know you’d like to use eXist-db to store, explore, and perhaps also publish your XML data. You downloaded eXist-db and have it running on your local machine, you downloaded and set up all the other resources listed above, and you're ready to get to work.

### At the command line …

1. Make a new directory for your project (`mkdir`)
1. Navigate into that directory (`cd`)
1. Make a copy of _properties.txt_ in this directory (`cp`)
1. Using a text editor (VSCode works here!), edit the properties according to your project requirements
1. Run the eXistentializer script according to the documentation directions
1. Check that your set-up worked as expected. Use `ls -a` to list files in your directory. Use `cat build.xml` (or one of the other created filenames) to view the file.
1. Type `ant` to build the application. This command creates an installable application file (_.xar_) in a _build_ directory, which will be created the first time you build. All eXist-db applications are packaged, distributed, and installed using these _.xar_ files.

### In the web browser …

1. Open a web browser and navigate to http://localhost:8080, which will open the eXist-db Dashboard.
1. Log in using the admin username and no password.
[screenshots]