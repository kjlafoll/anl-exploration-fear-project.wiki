All files and folders that are essential for FCond's functioning are in the CONDMain directory. Within CONDMain there are three subdirectories, Data_CONDexp, Resources_CONDexp, and Scripts. We will now go through each of these and identify their contents.

## Data_CONDexp

Data_CONDexp is where all your data outputs will be stored. Upon data collection, a folder will be created in Data_CONDexp that is named with your participant ID. Data will be saved within that ID folder as .txt files. The naming of data files will follow the following convention:

`{ParticipantID}-CONDData_{Time}_{Append}.txt`

Where `{ParticipantID}` is your entered ID, `{Time}` is the clock time on your local machine at the time of saving, and `{Append}` is a tag denoting the status of your data. Successfully completed experiments, run without interruption, will not have a tag appended. Aborted experiments are saved with a `QUIT` tag appended. You may also notice that data is saved not at experiment completion, but rather trial-by-trial. This is to ensure that no data, even incomplete data, are lost. Data are saved with a `temp` tag during an experimental run, and their tags are modified upon successful completion or abortion.

Txt files are comma separated, with 15 columns for the manipulated independent and dependent variables. Rows represent experimental trials, and cells contain the values for each variable with respect to their associated trial. The following variables are recorded in the output (descriptions included):

  1. CS_Duration # Duration of the conditioned stimulus, in seconds
  2. US_Duration # Duration of the unconditioned stimulus, in seconds
  3. Traceinterval_Duration # Duration of the trace interval, if a trace design, in seconds
  4. ITI_Duration # Duration of the inter-trial interval, in seconds
  5. CS_Type # Whether the conditioned stimulus is positive (i.e. fear associated) or negative (i.e. neutral associated)
  6. US_Stimulus_Name # File name of the presented unconditioned stimulus
  7. Reinforced # Whether the positive conditioned stimulus was reinforced (paired with fear associated unconditioned stimulus)
  8. Overlap # Whether the conditioned stimulus overlaps in presentation with the unconditioned stimulus, as in a delay design
  9. CS_Onset # The time point (cumulative) in the experiment at which the conditioned stimulus was presented
  10. US_Onset # The time point (cumulative) in the experiment at which the unconditioned stimulus was presented
  11. US_RT # The participant's reaction time to the unconditioned stimulus. Either single value or list of values if multiple responses.
  12. US_Offset # The time point (cumulative) in the experiment at which the unconditioned stimulus was erased
  13. FS_Response_Time # List of response time points (cumulative) during which a false start occured. Too many of these suggests that the participant chose to respond rapidly in lieu of attending to images.
  14. Trial # The trial number
  15. ID # The participant ID

## Resources_CONDExp

Resources_CONDExp is where files that are essential to FCond's functioning, such as images for stimulus and csvs for custom runs, are stored. There are 4 subdirectories:

  1. CS_IMAGES
  2. US_ABSENT_IMAGES
  3. US_PRESENT_IMAGES
  4. CUSTOM_RUNLISTS

Many fear conditioning experiments that rely on images for eliciting fear conditioned responses use images that are outside the public domain, such as the [International Affective Pictures System (IAPS)](https://en.wikipedia.org/wiki/International_Affective_Picture_System). To ensure that these images are protected, and to enable flexibility on FCond's part, you are responsible for curating stimuli. Images should be saved in their respective folders. Most image formats are acceptable (i.e. png, jpeg) and you can include any number of images. FCond samples images from these folders and checks to ensure that images are sampled proportionally. 

While you may include any number of images in these folders, only two will be loaded from the CS_IMAGES folder, one for the CS+ and another for the CS-. Please name these files `CS_POS.png` and `CS_NEG.png`. Alternatively, you can change the strings of the expected files in the CONDExp.py script, lines 82-83. By default, they are:

```
CS_POS_NAME = 'CS_POS.png'
CS_NEG_NAME = 'CS_NEG.png'
```

US_ABSENT_IMAGES should be populated with images of unconditioned stimuli that evoke a neutral response (to be paired with CS- and unreinforced CS+). US_PRESENT_IMAGES should be populated with images of unconditioned stimuli that evoke a fear response (paired with reinforced CS+). Feel free to include as many images in these two folders, named as you wish, as you'd like.

Lastly, CUSTOM_RUNLISTS is populated by default with a template custom runlist csv. Use this csv as a template for writing your own runlist. Make sure that all columns that are included in the template are included in your csv. Make sure that you rename your csv, as FCond automatically writes a new template to  CUSTOM_RUNLISTS on startup, as a precautionary measure should you accidentally delete the template.

## Scripts

Scripts houses the python scripts that are integral to the core functioning of FCond. CONDExp.py includes all the functions for installing essential python modules, drawing psychopy objects, monitoring and recording keypresses, saving data, and iterating through trials.

OK, now that you're familiar with the folder structure, and have curated images for the stimuli, it's time to [start FCond](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Running-FCond).