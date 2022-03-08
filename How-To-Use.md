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

The process of labeling consists of creating two sets of annotations for each image: 
1. a **pupil label** and 
2. an **eye bounding-box**

The pupil label is essential to train the network to segment properly the pupil in new images, while the eye bounding box is used to correctly guess the **scale** of the image so that we can resize it properly during the export phase.

## Pupil label
![pupil_2](https://user-images.githubusercontent.com/39329654/147875068-26c88f44-fa5d-4d0c-bc36-baad4dd83e0c.gif)
1. Navigate to the image that you want to label and click the `Draw Pupil` button or hit the `E` keyboard shortcut;
2. In the display window you can **click-and-drag** to create an ellipse;
3. **Move**, **Rotate** and **Adjust** the ellipse until it is matching the pupil underneath;
4. Hit `Enter` to confirm the label or `Backspace` to clear it

## Eye Bounding box
![bbox](https://user-images.githubusercontent.com/39329654/147875118-0c4ef20b-aae9-4a4e-af41-4ed1daeea35f.gif)
1. Navigate to the image that you want to label and click the `Draw BBox` button or hit the `Q` keyboard shortcut;
2. In the display window, you can **click-and-drag** to create a square that contains the eye;  
To make labeling faster, once you hit `Q`, the starting bounding box is in the same location as the last one drawn. This feature makes it much faster to draw bounding boxes for a series of images acquired from the same head-fixation context since the position of the eye should be constant.
3. **Move**, and **Adjust** the square until you are satisfied with the result;
4. Hit `Enter` to confirm the label or `Backspace` to clear it

## Image Adjustments
In order to make labeling easier, it is possible to perform some basic adjustments to the current image. The settings are in the `Image Adjustments` panel.

- **Invert image**: inverts the luminance values of the current image
- **Contrast regulation**: 
  - **Automatic contrast**: Contrast is automatically regulated.
    - Best Fit: white and black levels are set so that a small fraction of the pixels are saturated, but guarantees better stretch of the histogram
    - Min/Max: white and black levels are set to maximum and minimum intensity values in the image
  - **Manual Contrast**: **Black** and **White** sliders control the black level and the white level of the image.

## Image flagging
Images can be flagged with 2 different flags:
- **Blink**: for images that contain a blinking or a partial blinking event  
You can flag/unflag images as blinks by using the `B` keyboard shortcut.  
An image flagged as a blink will have the _blink_ keyword colored **green** in the top left corner.
- **Rejected**: for images that are not suitable for labeling and have to be excluded from the process  
You can flag/unflag images as rejected by using the `X` keyboard shortcut.  
An image flagged as a rejected will have the _rejected_ keyword colored **red** in the middle.

# How do I save?
There is no need to save the project.  
pLabeler automatically updates files in the project folder after every interaction. For example: 
- after adding new images to the project, a copy of each image is added to the `images` folder
- after drawing a new pupil label, a .png image of the label is automatically added to the `labels` folder

This means that you can stop labeling any time you want and resume from where you left by loading one existing project.

# Load an existing project

You can load an existing project by using the **Load Project** function in `File -> Load Project` or by using the keyboard shortcut `Ctrl + L`

![loadProject](https://user-images.githubusercontent.com/39329654/147874002-db1261b8-fe74-41e9-ba61-af5e1a9f23fe.png)

Browse for the `pLabelerProject.xml` file inside the folder of the project you would like to load and select `Open`.  
The Project will be loaded and you can resume labeling. 

# Export a labeled Dataset

Yo can export a labeled dataset with a folder structure compatible for training a [MEYE](https://www.pupillometry.it/) model by using the **Export dataset** function in `File -> Export Labeled Images`

![exportDataset](https://user-images.githubusercontent.com/39329654/147874527-ef929bae-1cd1-4b92-b135-fdc69220033c.png)

**NOTE!** pLabeler will export only images that satisfy **all** these criteria:  
1. Have a label for the pupil OR are flagged as _blink_
2. Have a label for the eye bounding box
3. Have not been flagged as _rejected_
