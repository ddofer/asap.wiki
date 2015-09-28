## Foreword
This short tutorial will help you install and get your hands on ASAP as quickly as possible, by demonstrating a basic usage of the framework. Obviously this won't get you to know all of its awesome features, nor will you get fully-optimized results. You will see, however, that the package can provide meaningful results, even with minimal tuning.

## Installation
### Dependencies 
ASAP is dependent on the following Python packages:
* Biopython
* NumPy
* Pandas
* scikit-learn

Tip: getting these packages is very easy using [Anaconda](http://continuum.io/downloads).

### Installing ASAP
For lack of demand from the public, we haven't yet bothered writing a proper installation script for the package, so you will have to simply clone it directly from GitHub:

`git clone https://github.com/ddofer/asap.git /choose/your/favorite/location`

Make sure that the _py/_ sub-directory is in your PYTHONPATH whenever you want to use ASAP.

### Testing
Open your favorite Python command-line interpreter and enter:

`from asap import *`

Ran smoothly without exceptions? Perfect. You are good to go.

## Getting to know ASAP - a basic tutorial
For demonstrating the power of ASAP, we will try our luck with the non-trivial task of predicting phosphorylation sites along protein sequences. Specifically we will focus on phosphoserine. Inside the _data/phosphoserine_ sub-directory, we have a toy dataset of phosphorylated proteins in the human proteome, taken from [UniProt](http://www.uniprot.org/). As the sole purpose of this dataset is providing an example for this tutorial, we didn't put a lot of efforts in creating and validating it, and it might be incomplete. Hence we do not recommend using it outside of this tutorial.

For convenience, I will assume that you save all files to your homedir; use whatever paths you like instead.

### Step 1 - Windows and features extraction
Using ASAP requires having a dataset of annotated sequences in LF format. Inside _data/phosphoserine_ there are two files: _annotated_seqs.lf_, which contains the full dataset of 4758 sequences, and _annotated_seqs_demo.lf_, which contains only the first 1013. Because we want things to run in a reasonable amount of time, and care less about performance right now, we will use the latter:

`annotated_seqs_file = open('<path_to_asap>/data/phosphoserine/annotated_seqs_demo.lf', 'rb')`

You will also have to choose where to save the extracted windows with features:

csv_output_file = open('~/window_features.csv', 'wb')

If you haven't already, now is a good time to import ASAP:

`from asap import *`

First, we need to define the window extraction parameters we are going to use. We will use the default parameters (meaning default features), except that we are going to filter all the windows that are not serine-centered, having the prior knowledge that only serine residues undergo phosphoserine so including windows of all the other 19 amino-acids is a waste of CPU time and disk storage.

`def windows_filter(window): return window.get_aa_seq()[window_extraction_params.window_hot_index] == 'S'`

`window_extraction_params = WindowExtractionParams(windows_filter = windows_filter)`

That's it. You are ready to extract:

`extract_windows_from_file(annotated_seqs_file, extract_annotations = True, csv_output_file = csv_output_file, window_extraction_params = window_extraction_params)`

Let it run for 10-20 minutes. It needs to produce a pretty big (163MB) CSV file containing 68807 windows, each having 735 features.

In fact ASAP is mainly a feature engineering framework, and you may, if you like, use it only for extracting features, later processing the output CSV file with your own preferred pipeline (you can also aid the method _get_windows_data_). However, ASAP can further help you to apply standard ML pipelines on top of the extracted features, obtaining descent results with minimal efforts. That's what we are going to do in the rest of the tutorial.