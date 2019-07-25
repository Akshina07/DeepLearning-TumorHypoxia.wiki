# DEEP_LEARNING_TUMOR_HYPOXIA PIPELINE

## 1. DATA DOWNLOAD:

  a. Download manifest file from GDC DATA Portal using a list of patient ID from **Molecular landmarks of tumor hypoxia across cancer type**(ref.1) Supplementary Table1.

  b. Split the manifest files into smaller sets to speed up the download since wsi images are large files as large as 5 GB

  c. The GDC Data Transfer Tool can be downloaded from https://gdc.cancer.gov/access-data/gdc-data-transfer-tool ( use either the user interface or for larger data sets use command line client )

    # FOR COMMAND LINE DOWNLOAD (you can create a conda environment)
    # For me it worked well with python version2.7 but not with python 3.7
    $  ./gdc-client download -m manifest.txt

## 2. DATA PRE-PROCESSING:

### I. TILE GENERATION

   a. The 13031 images were split into 362 directories with 50 images each. The splitting was done in ascending order of the number of tiles. The number of tiles per image was calculated using DeepZoom Generator class _**(sort_num_tiles.py)**_ which is an OpenSlide object wrapper. (refer https://openslide.org/api/python/)

   b. Tiles for each of the directory were written in an initially empty directory tile_out (362 such directories). Tiling was done using _**deepzoom_tile.py**_

[[images_git/data_org_overall,=.png]]

   c. Tiling can be carried out for a one particular magnification **_(refer code deepzoom_tile.py)_**. This will ensure efficient memory and file number management.

    # USING DEEPZOOM.PY FOR A SINGLE SLIDE (create a conda environment openslide-python)
    $ pip install openslide-python
    $ python deepzoom_tile.py -s 229 -e 0 -j 32 -B 25 --output= <path to output folder>  <slide path>
    # s: pixel size, e: overlapping, -j: number of processes, B: background threshold

### II.	LABELLING AND SPLITTING INTO TEST TRAIN AND VALID 
   a. Labels were generated using buffa signature pan_cancer_hypoxia_scores. The protocol snippet is given below.

   b. The scores were normalized by calculating the Z-values. The difference between the median of the Z-values and Z-value was scaled to the range [-1,1]. The scores above zero were labelled 1 and others as 0. 

    # LABELLING
    filename=<path to score file>
    from scipy import stats
    import statistics as sc
    data=np.array(pd.read_excel(filename,sheet_name=None))[:,1:2] #selects buffa scores in order of patient id.
    data_normal=stats.zscore(data)
    median=sc.median(data_normal)
    data_diff=data_normal-median
    data_final=np.iterp(data_diff,(data_diff.min(),data_diff.max()),(-1,1))
    label=[]
    for score in data_final:
	if(score>0):
		label.append(1)
	else 
		label.append(0)
    #You can map the labels to the patient id and save in a separate csv file 

   c. The labels mapped to the patient ID’s were saved in the file _**labels.xlsx**_. 

   d. The tiles were split into three mutually exclusive sets: train, test and valid. It was made sure that the sets are patient exclusive i.e. all the tiles for a particular patient reside completely in one of the tree sets. The sorting was done using _**sort_train_test_valid.py**_. On sorting the data is stored in _**“All”**_ directory in each tile_out directory. The image names are appended with the class they belong to. (test_*/valid_*/train_*). One can select images of a particular magnification by specifying -m argument on the command line and specify different split percentages.

   e. The data in the “All” directory is sub-grouped into two folders label_0 and label_1 using _**label_images.py**_.

## 3. TRANSFER VALUE GENERATION USING INCEPTIONV3 IMAGENET

   a. The tiles were used as input to _**inception_extract_transfer_values.py**_. The transfer values function from inception library python was used to generate bottle neck values and save the value along with labels in a csv (This is done for each directory separately)

   b. Each CSV has dimensions num_images X 2050 (2048 features, 1 label, 1 patient) 

   c. For running the scripts, clone the GitHub repository TensorFlow-Tutorials (git clone https://github.com/Hvass-Labs/TensorFlow-Tutorials.git )
        
## 4. TRAINING AND EVALUATION
### I. LABEL BALANCING AND PRE-PROCESSING
   a. The transfer value CSV were merged for a particular tumor type BRCA- breast cancer _**(refer group_cancer_type.py)**_. 4 CSV files were created i.e. 2 for labels and 2 for feature values. 

    # EXAMPLE (resources reqd: cancer_type.csv)
    $ python group_cancer_type.py --n1=0 --n1=262 –type=” BRCA”
    # OUTPUT
    BRCA_DATA_TRAIN.csv, BRCA_DATA_TEST.csv, BRCA_LABELS_TRAIN.csv,    BRCA_LABELS_TEST.csv
		
   b. The training data can be directory used in the fit generator to split into validation set or 
_**split_train_valid_features.py**_ can be used.

    # EXAMPLE WITHOUT BALANCING 
    $ python split_train_valid_features.py 
    # OUTPUT
    BRCA_DATA_ONLYTRAIN.csv, BRCA_DATA_VALID.csv, BRCA_LABELS_ONLYTRAIN.csv, BRCA_LABELS_VALID.csv

   c. It was ensured that the proportion of data with each label is maintained i.e. 1:1 ratio maintained for hypoxic and non-hypoxic tiles. _**(refer balance_labels.py)**_

### II.	HYPERPARAMETER TUNING 

   a. Hyperparameter tuning is choosing a set of optimal hyperparameters for a learning algorithm. Performed hyperparameter tuning on a small chunk of the dataset using various combinations of optimizers, activation functions, epochs, batch size and losses. 

   b. Selected the set of parameters who gave best training metrics on the dataset. _**(refer hyper_param_tuning.py)**_

### III. TRAINING
   a. Two Layer Models: **One fully connected layer (tanh)** and **one classification layer (binary or softmax)**

   b. Multi-layered Models: Several **batch normalization dense layers (tanh and reLU)** and a **final classification layer**. Used dropouts at each layer to prevent overfitting.

   c. Parameters Used: loss: mean_squared_error/ spare_categorical_crossentropy, optimizer: SGD (lr=0.01, momentum=0.8) or Adam.

   d. Refer _**model.py and model.sh**_ (for training layers and submission specifications)

   e.Built the model using **Keras API** and ran using several epochs and batch sizes.

### IV. EVALUATION

   a. Calculated auc_scores, accuracy and F1-scores for training, testing and validations sets. 

## 5. RESNET FINE TUNING MODEL

   a. Downloaded data for only one tumor type: Breast Cancer (BRCA); refer 1.

   b. Tiled the images at magnification 5.0, sorted into training, validation and testing sets, and labelled the tiles into label_1 and label_0 (same as the protocol described above)

    # DATA ORGANIZATION
    data_resnet_images/
    train_slides5x/label_1/		train_slides5x/label_0/
    valid_slides5x/label_1/		valid_slides5x/label_0/
    test_slides5x/label_1/		test_slides5x/label_0/

   c. Trained the model using pre-trained Keras50. Fine-tuned the model by setting the base resnet model as non-trainable and adding the classification layers. _**(refer train_resnet.py)**_


