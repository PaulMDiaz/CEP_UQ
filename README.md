Uncertainty Quantification for Capacity Expansion Planning

This requires python 2!

Navigate to the CEP_UQ/ folder and type:

conda env create -f environment.yml

Then activate the environment with:

conda activate CEP_UQ

Clone the active subspace rep:

git clone https://github.com/paulcon/active_subspaces.git

Now change to the active subspaces directory with:

cd active_subspaces/

And install the active subspaces GitHub repo with:

python setup.py install

(If this step fails make sure that each of the active subspaces required python libraries are installed to the conda env)

You should be good to open the notebooks now with:

jupyter notebook

or,

ipython notebook


Cheers!

Paul
