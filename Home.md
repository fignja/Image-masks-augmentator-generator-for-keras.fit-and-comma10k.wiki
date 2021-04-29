Welcome to the Image&masks augmentation/generator class for keras.fit use with comma10k dataset!

This project was made for better NN tests and training from [commaai/comma10k](https://github.com/commaai/comma10k) dataset.

For use of this project the generator class should be initialized.

This class automatically rotates the images and their masks on the random angle, randomly horizontally flips them, the images can be cropped and zoomed on the random/fixed size.

The full resolution images (874x1164) and their masks can be also automatically resized to any smaller resolution for keras.fit method.
The resolution of masks can be proportionally smaller then corresponding images.

Also the car interior can be cropped from images and masks so the classification tasks become less on the car interior class.

