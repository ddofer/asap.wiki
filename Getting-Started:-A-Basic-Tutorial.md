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