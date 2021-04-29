Welcome to the Image-masks-augmentator-generator-for-keras.fit-and-comma10k!

This project are made for better NN training from [commaai/comma10k](https://github.com/commaai/comma10k) dataset.

For use of this project for NN training the generator class should be initialised like:

from imutils import paths
image_folder_name='imgs'
masks_folder_name='masks'
#initialize the list of images and masks names
#8000 is for the fully processed part of images from 10000 full dataset

train,test,trainy,testy = train_test_split(list(paths.list_images(image_folder_name))[:8000],list(paths.list_images(datas2))[:8000],test_size=0.05)




sp=SimplePreprocessor(width = 96,height = 64,angle=5,outw=96,outh=64,GREY=True)


aap=DatasetGenerator(train,trainy, batchSize=20,preprocessors=[sp]).generator()


aav=DatasetGenerator(test,testy, batchSize=20,preprocessors=[sp]).generator()


model.fit(
	aap,
	steps_per_epoch=380,
	validation_data=aav,
	validation_steps=20,
	epochs=5	,
	max_queue_size=1,
	callbacks=callbacks, verbose=1)
