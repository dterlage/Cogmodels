# Cognitive Models of Language Learning

## External links
The following datasets were used:
  - BLiMP dataset: https://github.com/alexwarstadt/blimp
  - CHILDES Clinical English Conti-Ramsden Corpus 4: https://talkbank.org/childes/access/Clinical-Eng/Conti/Conti4.html
  - Simple Wikipedia: https://huggingface.co/datasets/rahular/simple-wikipedia

The following software was used:
  - L2 syntactic complexity analyzer: https://aihaiyang.com/software/l2sca/

## Repository content

### Data cleaning
To clean the data from the CHILDES dataset run `Cleaning.ipynb` and adjust the following:
```
zip_path = "/content/Conti4.zip"
extract_path = Path("/content/Conti4")
output_path = Path("/content/cleaned_transcripts")
output_zip = "/content/cleaned_transcripts.zip"
```
The results can be found in the folder `cleaned_transcripts`.

### Training the models
To install the required packages, run: 
```
pip install -r requirements.txt
```

All code related to input sequence generation, model definition, and training can be found in `LSTM_training.ipynb`

To train the models, run `LSTM_training.ipynb`.

If necessary, adjust the following variable to point to the location of `merges.txt` and `vocab.json` relative to the current working directory:
```
BPE_DIR = "trained_models/bpe"
```

A shared Google Drive folder was used to store intermediate and completed training runs. The code responsible for accessing Google Drive has been commented out, so the models can be trained without connecting to Google Drive.

The trained models are available in the `trained_models` folder.

### Running BLiMP evaluation
The BLiMP evaluation can be run using `BLiMP.ipynb`.

If necessary, adjust the following variable to point to the location of `merges.txt` and `vocab.json` relative to the current working directory:
```
BPE_DIR = "trained_models/bpe"
```

If necessary, also adjust the following variable to point to the folder containing the M8, M16, M32, and M64 model folders:

```
BASE = 'trained_models'
```

BliMP evaluation results can be found in `blimp_sva_results.csv`.

### Complexity
The results of the L2 syntactic complexity analyzer can be found in the folder `Results_L2SCA`.
To get the median of the results of the L2 syntactic complexity analyzer use the content of the folder `Results_L2SCA` and run `Complexity.ipynb`.


### Subject-verb agreement
The process and results of analyzing the narratives for subject-verb agreement can be found in `SLIsubjectverb.ipynb`.
To get the results, fill in the narratives found in the folder `cleaned_transcripts/SLI-frog/xxx.txt` and `model_sentences/model_xx_output.txt`, x being the numbers.

### Generating output sentences
In order to generate output sentences for each of the models, you can run the file `model_sentences/generate_sentences.ipynb`. This code has already been run, and the results per model are saved in the same folder as the code. `model_sentences/files_per_output` contains the same sentences but split in two files per model, so that they have an appropriate size to be put into the complexity analyzer. 
