After [running FCond](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Running-FCond), you will be presented with a simple GUI:

First, input your desired participant ID. Second, choose between a 'Preset' design, or a 'Custom' design. FCond comes with a variety of preset procedural options and can use these [presets](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Preset-Designs) to pseudorandomly generate an experimental runlist. Alternatively, you can load in a custom runlist for greater oversight. Here, we'll discuss the available preset options. A second GUI will appear after confirming your participant ID and 'Custom' design. This second GUI will ask you to enter the full filename of a custom runlist located in the custom runlist folder. The custom runlist must be a csv and the filename specified must include '.csv' in the filename.

FCond comes with a template for custom runlists in the custom runlist folder and, in case of an accidental overwrite, writes a new template on start. This template is titled 'runlist_template.csv'. The template runlist includes 10 trials (indicated by rows in the csv). You can add to or shorten your custom runlist by adding or deleting rows. The template also includes the following columns:

  1. cs_duration # Duration of the conditioned stimulus, in seconds
  2. us_duration # Duration of the unconditioned stimulus, in seconds
  3. traceinterval_duration # Duration of the trace interval, if a trace design, in seconds
  4. iti_duration # Duration of the inter-trial interval, in seconds
  5. cs_type # Whether the conditioned stimulus is positive (i.e. fear associated) or negative (i.e. neutral associated). Type either CS+ or CS-
  6. us_stimulus_name # File name of the presented unconditioned stimulus
  7. reinforced # Whether the positive conditioned stimulus was reinforced (paired with fear associated unconditioned stimulus). Type either True or False
  8. overlap # Whether the conditioned stimulus overlaps in presentation with the unconditioned stimulus, as in a delay design, or doesn't, as in a trace design. Type either True or False

All runlists MUST include the above columns. To include habituation trials, type **'NA - Habituation'** into the cells under columns 'us_duration', 'us_stimulus_name', 'reinforced', and 'overlap'.

It is important to remember that when using the template, be sure to rename your runlist before you starting FCond, as FCond will write a new template to 'runlist_template.csv' on start.