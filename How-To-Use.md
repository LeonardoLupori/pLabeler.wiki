# Content
1. [Create a new Project](#create-a-new-project)
2. [Add images to the project](#add-images-to-the-project)
3. [Labeling Images](#labeling-images)
4. [How do I save?](#how-do-i-save)
5. [Load an existing project](#load-an-existing-project)
6. [Export a labeled Dataset](#export-a-labeled-dataset)


# Create a new Project
The labeling that you do in pLabeler happens inside a **Project**. A project consists of a folder containing all the important data for you to do your labeling.  
In order to start labeling the first thing that you have to do is create a new project.  
You can create a new project following these steps:  
1. Click `File -> New Project` or use the keyboard shortcut `Ctrl + N` 
2. Select where you want to save your project folder
3. Input some info about your new project

    ![newProject](https://user-images.githubusercontent.com/39329654/147857152-0a18da2c-2d2c-4f63-9ebf-6b7c9b3eca83.png)
4. Hit `OK`. You just created your first pLabeler project 😃.

> ## What's inside a project?
> pLabeler takes care of managing all the images and files inside of the project folder for you so you should almost never have to manually go through the content of the folder. However, here is a brief explanation of how a project folder is structured.
> A project folder contains the following elements:
> - a `pLabelerProject.xml` file. This file contains the main information on all the images that you labeled so far;
> - a `frames` folder containing all the images that you added to your project in .png format;
> - a `labels` folder containing pupil labels for all the images that you labeled so far in .png format;
> - a `backups` folder, supposed to keep zipped backups of the labeling, not used in the current version;
> - one additional folder is created every time you decide to export the labeled images in a dataset.

# Add images to the project


# Labeling Images

# How do I save?

# Load an existing project

# Export a labeled Dataset