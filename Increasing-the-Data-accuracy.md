1. Data augmentation

Making more new data in order to increase the train data. ( we make a data generator "datagen")

We will use rotation range to ten percents to have more pictures randomly between 0 and 10 degrees, zoom_range to 0.1 and height_shift_trange= 0.1  and width_shift_range to 0.1. 

then we correct the ```model.fit``` to ```fit_generator```, then ```datagen.flow```

Now, after doing such things, the validation accuracy gets better. 


