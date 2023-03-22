# 00 review

In section [00 start here](https://github.com/Pittsburgh-NEH-Institute/hoaXed/wiki/00-start-here) we cover initial app setup, installing the application to your local instance of eXist-db, and VSCode syncing.

# Directory structures

Could you keep all of your data and code in the root directory of your application? Yes, you could, and your app would still work provided you wrote your file paths correctly. Technically, we could write the whole app in just a handful of files. But what happens when you forget a file name for something you need to edit? Or if you receive an error that doesn't include a line number on a file that contains 25 different features? What if you make a change to one line of code, and it breaks something else you didn't anticipate?

If directory structure isn't strictly required for app function, we understand that organization is important for human readability and developer experience. This principle in software development is called “separation of concerns”. We will talk in more detail about this concept in later stages, but for now we want to highlight that keeping our data (the XML files, in our case) separate from other pieces of the app lays some important informational groundwork for later.

If you set `create_directory_structure` to `true` in your properties during initial eXistentializer set up, then you already have a `data` directory set up.

## In VSCode …

Once you’re sure that your sync is set up correctly, you can open a `zsh` or `bash` shell directly in VSCode. You can also work directly in terminal as well if that's what you're comfortable with, but check that your sync is established or expect to rebuild and reinstall your app frequently.

<img width="1428" alt="image" src="https://user-images.githubusercontent.com/22054638/226956943-227f3fd3-1d5d-4334-b9e6-ea69aea316ea.png">

### Adding data

If you're ready to make an edition, you probably already have your data living somewhere else on your filesystem. The best way to move it over is to simply copy it. We'll create some directories and copy the files over using the shell terminal you just opened.

#### A note on copying data

In our experience, we found inconsistencies and errors in our data while creating the app that required us to edit a dataset we hoped would be stable. You may find your XML modeling doesn't quite suit your research questions as well as you thought it would, and that may require changes to your markup that result in significant changes to the data. Pick one data set to become the single source of truth and make changes only to that data directory (either the original or the app data). If you find a need to maintain both directories, mirror the changes by copying and writing over the secondary directory each time you make a change. Consistency and documentation are key!

1. Change to the `data` directory with `cd data`
1. Make a new directory using `mkdir your-directory-name`. We used `hoax_xml` for our main data.
1. Change to the directory you just created with `cd your-directory-name`. In our case that command looks like `cd hoax_xml`
1. Now we can use `cp`, the copy command, to copy our data from the directory it currently lives in. For us that looks like: `cp ~/Desktop/pr-app/data/hoax_xml/*.xml .`
> _The formatting for `cp` is `cp source-path destination-path`. In this case the destination is the current directory, so we just use a dot to represent that._

We return to the `data` directory and repeat the same steps for our `aux_xml` and `schemas` directories. If your schemas were not previously in a separate directory and you have associated them to your files, you do need to edit file associations. If you're doing this at scale, it might be worthwhile to complete this step before adding the data to the application.

You may want to open the data files in the eXist-db editor eXide (accessible from the Dashboard at localhost:8080) to check that things look correct! If you're using non-standard character encoding, this is the right time to start troubleshooting.

# Dashboard icons

This is an undocumented feature of eXist-db to our knowledge, so we're covering it early! If you would like a custom icon in the eXist-db Dashboard, add a file called `icon.png` to your root directory, rebuild, and reinstall the application. You can see an example of the default icon (left) and custom icon (right) below.

<img width="433" alt="image" src="https://user-images.githubusercontent.com/22054638/226975169-02c9ebef-0b4c-49a4-986f-7765185ed9c1.png">

# Review

In this section, we introduced “separation of concerns” to highlight the importance of consistent data management. We also highlighted that even great data can reveal its limitations during the development process, along with strategies for maintaining a stable and usable dataset. Finally, we covered Dashboard icons and how to add one to your application.