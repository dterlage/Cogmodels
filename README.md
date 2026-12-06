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

### Complexity
The results of the L2 syntactic complexity analyzer can be found in the folder `Results_L2SCA`.
To get the median of the results of the L2 syntactic complexity analyzer use the content of the folder `Results_L2SCA` and run `Complexity.ipynb`.


### Subject-verb agreement
The process and results of analyzing the narratives for subject-verb agreement can be found in `SLIsubjectverb.ipynb`.
To get the results, fill in the narratives found in the folder `cleaned_transcripts/SLI-frog/xxx.txt` and `model_sentences/model_xx_output.txt`, x being the numbers.

### Generating output sentences
In order to generate output sentences for each of the models, you can run the file `model_sentences/generate_sentences.ipynb`. This code has already been run, and the results per model are saved in the same folder as the code. `model_sentences/files_per_output` contains the same sentences but split in two files per model, so that they have an appropriate size to be put into the complexity analyzer. 
