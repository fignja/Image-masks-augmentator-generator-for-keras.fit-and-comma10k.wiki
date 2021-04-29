Welcome to the Image-masks-augmentator-generator-for-keras.fit-and-comma10k wiki!

For use of this project the generator class should be initialised like:

datas='imgs'
datas2='masks'
#initialize the list of data and labels
data=[]
labels=[]

train,test,trainy,testy = train_test_split(list(paths.list_images(datas))[:8000],list(paths.list_images(datas2))[:8000],test_size=0.05)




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
