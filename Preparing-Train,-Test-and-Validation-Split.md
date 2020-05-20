### Create final train, test and validation files for the model

For our model, we require different types of training data. 
1.) For the mixed training, which requires both training and synthetic data
2.) For synthetic training, which requires synthetic data only.
3.) For real training, which requires real data only for training.

To obtain text files, for train, test and validation, run the following:

`python3 scripts/train_test_split.py`

After executing this, five files will be created, annot_realTrain.txt, annot_realTest.txt, annot_realValidation.txt, annot_synthetic_only.txt and annot_mixed.txt in _label_data_. The files will be in the format _<Image_Location>+' '+<Corresponding_Label_Text>_