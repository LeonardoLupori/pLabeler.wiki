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
You can add images to the project either from **image files** _(jpg, png or tiff)_ or from a **video**:
### from images
1. Select `File -> Add images to current Project -> from files`
2. Browse to the location of the images that you want to add
3. Select one or multiple images and hit Open.

### from a movie
You can automatically extract frames for labeling from a video file.  
1. Select `File -> Add images to current Project -> from video`
2. Browse to the location of the video that you want to extract frames from
3. Select it and hit Open.

There are two modes for extracting frames from a movie:
- **Random sample**: extracts a set number of frames randomly from the movie. This method is very fast, but will often miss frames showing low-probability events like blinking or slight movements.
- **PCA-Based**: extracts a set number of frames, making sure that they are as different as possible from one another. This method usually catches low-probability events in the video, but it's slower.

After you added some images they will show in the display window and you can go through them by pressing the `Prev Image` and `Next Image` buttons or alternatively the keyboard shortcuts `A` and `D` to go back and forward respectively.

Images will also be copied in the `images` folder inside the project folder.

# Labeling Images

The process of labeling consists of creating two sets of annotations for each image: a **pupil label** and an **eye bounding-box**. 
The pupil label is essential to train the network to segment properly the pupil in new images, while the eye bounding box is used to correctly guess the **scale** of the image so that we can resize it properly during the export phase.

### Pupil label
1. Navigate to the image that you want to label and click the `Draw Pupil` button or hit the `E` keyboard shortcut;
2. In the display window you can **click-and-drag** to create an ellipse;
3. **Move**, **Rotate** and **Adjust** the ellipse until it is matching the pupil underneath;
4. Hit `Enter` to confirm the label or `Backspace` to clear it

### Eye Bounding box
1. Navigate to the image that you want to label and click the `Draw BBox` button or hit the `Q` keyboard shortcut;
2. In the display window, you can **click-and-drag** to create a square that contains the eye;  
To make labeling faster, once you hit `Q`, the starting bounding box is in the same location as the last one drawn. This feature makes it much faster to draw bounding boxes for a series of images acquired from the same head-fixation context, since the position of the eye should be constant.
3. **Move**, and **Adjust** the square until you are satisfied with the result;
4. Hit `Enter` to confirm the label or `Backspace` to clear it


# How do I save?

# Load an existing project

# Export a labeled Dataset