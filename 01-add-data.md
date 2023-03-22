# 00 review

In section [00 start here](https://github.com/Pittsburgh-NEH-Institute/hoaXed/wiki/00-start-here) we cover initial app setup, installing the application to your local instance of eXist-db, and VSCode syncing.

# Directory structures

Could you keep all of your data and code in the root directory of your application? Yes, you could, and your app would still work provided you wrote your file paths correctly. Technically, we could write the whole app in just a handful of files. But what happens when you forget a file name for something you need to edit? Or if you receive an error that doesn't include a line number on a file that contains 25 different features? What if you make a change to one line of code, and it breaks something else you didn't anticipate?

If directory structure isn't strictly required for app function, we understand that organization is important for human readability and developer experience. This principle in software development is called “separation of concerns”. We will talk in more detail about this concept in later stages, but for now we want to highlight that keeping our data (the XML files, in our case) separate from other pieces of the app lays some important informational groundwork for later.

If you set `create_directory_structure` to `true` in your properties during initial eXistentializer set up, then you already have a `data` directory set up.

## In VSCode …

Once you’re sure that your sync is set up correctly, you can open a `zsh` or `bash` shell directly in VSCode. You can also work directly in terminal as well if that's what you're comfortable with, but check that your sync is established or expect to rebuild and reinstall your app frequently.

<img width="1428" alt="image" src="https://user-images.githubusercontent.com/22054638/226956943-227f3fd3-1d5d-4334-b9e6-ea69aea316ea.png">



 discuss data directory structure
- add files and rebuild (or edit files in VSCode directly)
- add icon.png
- rebuild and reinstall after icon.png is added