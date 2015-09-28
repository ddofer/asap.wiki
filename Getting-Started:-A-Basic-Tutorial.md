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

