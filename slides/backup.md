# Backup slides

-

-

[![Software Carpentry](./images/swc.svg) <!-- .element width="500px" -->](https://software-carpentry.org) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![Data Carpentry](./images/dc.svg) <!-- .element width="300px" -->](https://datacarpentry.org)

Notes:
This requires some programming.
Fortunately,
there are organisations that can help with learning to do so.

-

[![Logo of the Data Stewards Network](./images/data-stewards.svg) <!-- .element width="400px" -->](https://datastewards.net/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![Logo of the Society of Research Software Engineering](./images/socrse-knockout.png) <!-- .element width="400px" -->](https://society-rse.org)

Notes:
There is also professionalisation in those who look after data and software,
and train researchers in how to do so.

-


[![Screen shot of the article "the war over supercooled water"](./images/supercooled-water.png) <!-- .element width="1000px" -->](https://physicstoday.scitation.org/do/10.1063/pt.6.1.20180822a/full/)

Notes:
In 2011, a discrepancy was found between the results of two groups regarding computing the predited properties of an unexplored part of the phase diagram of water. One group wanted to understand the difference, the other ignored them and kept publishing anyway. In 2013, the former asked the latter for their code to try and understand the source of the discrepancy. They got no response. In 2016, the latter group published in Nature, with the phrase "scripts available on request". The former group asked again, and got nothing, until they approached the editors of Nature to ask the authors to keep their word. Once they had the code, within a week they had narrowed the differences in approach to a handful, and after a couple of months of testing they identified the issue. The more reticent group had made an unusual choice in their initial conditions for their Monte Carlo, and when this was done in the other setup, it gave a similar result. This was published in 2017, shortly after the PI of the latter group had passed away. Had both groups been fully open with their methodology, six years of arguments and bitterness would have been avoided, and everyone could have spent their time on more productive things.

-

# Lattice

-

$$\int \mathcal{D}[\Phi] \mathrm{e}^{-S[\Phi(x, t)]} O[\Phi(x, t)]$$

Notes:
Computational quantum field theorists only want one thing
and it's analytically incalculable.

-

<div style="float: left; width: 60%; height: 100%; vertical-align: middle;">

$$\int \mathcal{D}[\Phi] \mathrm{e}^{-S[\Phi(x, t)]} O[\Phi(x, t)] \\\\
= \lim_{N\rightarrow\infty} \frac{1}{N} \sum_{n=1}^{\infty} O[U]$$

</div>

<div style="float: right; width: 40%; height: 100%; vertical-align: middle;">

![A three-dimensional lattice of points](./images/lattice.svg) <!-- .element style="width: 100%;" -->

</div>

Notes:
So what do?
Computers hate integrals,
so let's discretise everything.
Firstly,
discretise the spacetime to a lattice of points.
Then,
discretise the integral,
so we instead sum over some finite number of samples,
distributed with probability weight $\mathrm{e}^{-S[\Phi]}$.
(Note we Wick rotate to Euclidean time so the action can be real.
If $S[\Phi]$ is complex,
e.g. has a chemical potential,
the problem is harder.)
And we can't put Grassman variables into a computer,
so we have to integrate out the fermion fields,
so the state of the system is just the gauge field,
which sits on the links between adjacent sites.

-

- Ensemble: $O(1000)$ configurations
- Typical volume: $96 \times 48^4$
- Space-time dimensions: 4
- $\mathrm{SU}(3)$: $3 \times 3 \times 2$ real numbers
- Double precision: 8 bytes per number

Total: 5.5TiB <!-- .element class="fragment" -->

$O(100\mathrm{k})$ GPUh <!-- .element class="fragment" -->

Notes:
So if the gauge field is the state of our system,
we need to store it so that we can compute observables on it.
Since many observables can be computed on it,
we don't want to throw it away,
but instead share it so that others can make use of it.
But since we typically want more than one point per observable,
we need multiple ensembles.
How do we share tens of terabytes of data?

-

![ILDG logo](./images/ildg.svg) <!-- .element height="100px" -->

![Map of the world showing ILDG regional grids](./images/ildg-map.svg) <!-- .element height="500px" -->

Notes:
The International Lattice Data Grid defines
specifications on how to exchange gauge configurations.
They also provide an identity management service,
and reference implementations for a standards-compatible
metadata catalogue and file catalogue.
The task of deploying these,
and providing storage elements to actually host the binary configurations,
is delegated to Regional Grids.
Currently,
communities are gradually trying to restart their Regional Grids,
after a period of unfunded inactivity.

-

<div style="float: left; width: 40%; height: 100%; vertical-align: middle;">

![Three-dimensional operator with a line connecting sites in the shape of a "+" outlined](./images/lattice_operator.svg)

</div>

<div style="float: left; width: 60%; height: 100%; vertical-align: middle;">

![Zenodo logo](./images/zenodo.svg) <!-- .element height="100px" class="fragment" -->

![Illustration of a piece of text showing citations to software as described in the notes](./images/name-software-with-modifications-editable.svg) <!-- .element height="300px" class="fragment" -->

</div>

Notes:
Once we have generated our ensemble of field configurations,
we then need to actually compute observables on them,
so we can perform the ensemble average that will approximate the integral.
The output of this will typically be much smaller than the configuration,
and the process will require access to the configurations and to HPC resources,
so we will want to share the output of this
so that others can reproduce our subsequent analysis.
Where can we do this?
[click]
Zenodo is one possible location:
it is hosted by CERN,
so is going to be around for a while,
and provides DOIs for records.
Its capacity is limited,
so we can't store configurations there,
but for up to 50GiB per paper it's a good choice.
What about if we want others to be able to reproduce these computations?
[click]
It's not sufficient to describe the algorithm used,
as implementations vary.
We must specify the name of the software used,
so that others may find it.
Even if that software isn't released publicly
(which it should be),
having a name lets readers know if different work used the same software
Specifying a version number lets others know what later changes
you won't have had incorporated when you ran the code.
And providing any changes you made to the software is crucial.

-

![Image showing a diagram of a 3D lattice of points with an arrow pointing to the ILDG logo](./images/lattices-to-ildg.svg) <!-- .element width="400px" -->

![Diagram showing icon representing large blocks of data with an arrow pointing to the HDF5 logo](./images/hdf5-for-more.svg) <!-- .element width="600px" -->

![Diagram showing icons illustrating columned data and plots on the left, with arrows pointing to a CSV file icon on the right](./images/csv-for-columns.svg) <!-- .element width="300px" -->

Notes:
Your data release wants to have raw data,
final data,
metadata and analysis parameters,
and potentially also input files for the HPC computations that led to the raw data.
In terms of data formats,
we already discussed that for configurations we use the ILDG standard formats.
In terms of what we include in our data release,
large data should ideally be packed into a standardised binary format like HDF5.
If your HPC code doesn't produce data such a format,
you can package it,
but it's good to also include the original raw data
in case anything was lost or corrupted in the translation.
Smaller data,
in particular those that non-computational specialists may want access to,
should be a plaintext tabular format like CSV,
that is widely supported by spreadsheet software
in addition to more programmatic data analysis tools.

-

Data $\rightarrow$ ⬛🪄 $\rightarrow$ ✨Results✨

Notes:
Now we have our data in order,
we need to open the black box and look at the analysis more closely.

-

![Flowchart of the steps in a typical lattice computation](./images/workflow-diagram.svg)

Notes:
Here's a representative, relatively simple lattice analysis workflow.
Each input file might be used to compute multiple observables,
but all classes of file might not be present for all ensembles.
Each output plot may depend on a different subset of ensembles,
or a different set of intermediary parameters.
How might we approach analysing this?

-

![Hands at a keyboard](./images/finger-pressing-computer-keyboard.jpg) <!-- .element height="600px" -->

Notes:
The most naive approach would be to manually invoke each computation by hand.
This would be quite laborious,
and as we discussed earlier,
is prone to errors.
If the data or one of our tools changed,
we'd need to work out what to re-run,
and make sure all the old data were purged.

-

~~~ bash
#!/bin/bash

for ensemble in $(cat ensembles)
do
    for channel in $(cat channels)
        do
        python -m analysis.compute_mass ${ensemble} ${channel} \
            > results/${ensemble}/${channel}.dat
        # ...
    done
    # ...
done

# ...
~~~

Notes:
A shell script is a step up from doing everything by hand,
and is much more auditable later.
Equally,
we could write a Python program that imports our various tools as libraries,
and encode the entire analysis as a Python program that way.
This does however mean that if even if most of our data and code haven't changed,
we still need to re-run everything.
And even if we have steps that don't depend on each other,
we can't easily utilise parallelism and run them at the same time.
We could try and implement such functionality,
checking modification dates,
caching last run times,
and spinning out parallel processes at various points,
but that's a lot of functionality that isn't our specialism&mdash;surely
someone else has encountered this problem before?

-

```shellsession
$ cp ensemble1/effective_mass_g5.pdf ../paper/effective_mass_g5_ensemble1.pdf
$ cp ensemble2/effective_mass_gk.pdf ../paper/effective_mass_gk_ensemble2.pdf
$ cp code/analysis/spectrum_summary.pdf ../paper/
$ cp code/analysis/spectrum_summary.tex ../paper/
$ cp code/analysis/metafit.pdf ../paper/
$ cp code/analysis/spectrum_definitions.tex ../paper/
...
```

Notes:
Now,
we've taken steps to generate all of our results automatically,
but there are still some things we're having to do manually&mdash;namely,
keeping all of the TeX and image files we're generating in sync.
If each file is manually copied in when it is changed,
then it is all too easy for some to be forgotten,
meaning that our paper is in an inconsistent state,
where different figures reflect different underlying data.

-

```
$ tree assets
assets
├── definitions
│   └── spectrum.tex
├── plots
│   ├── effective_mass_g5_ensemble1.pdf
│   ├── effective_mass_gk_ensemble2.pdf
│   └── spectrum_summary.pdf
└── tables
    └── spectrum_summary_table.tex

4 directories, 5 files
```

```tex
\includegraphics{assets/plots/spectrum_summary.pdf}
```

Notes:
To avoid this,
it can be a good idea to generate all outputs to be included in a publication
in a single `assets` directory.
This can then be deleted from your LaTeX project and replaced afresh
each time you run your workflow.
When you're ready to publish,
you can also delete the `assets` directory generated by the workflow
and regenerate it completely from scratch,
to make sure that no leftover files from previous runs are present.
There are a couple of things to be careful of:
firstly,
make sure your filenames are all different,
even if they are in different directories.
Otherwise the arXiv will refuse to render your file.
Secondly,
if you publish in Physical Review,
the upload tool completely ignores directory structure,
so the preview PDF will fail to generate.
This doesn't matter&mdash;you can proceed without this,
as the editorial office will do the compilation,
but it's annoying and I've complained at APS repeatedly about this.

---

# Example

-

## [arXiv:2410.19484](https://arxiv.org/abs/2410.19484)

![Screenshot of the cover of the above linked paper](./images/2410.19484.png) <!-- .element width="500" -->

![Screenshot of a section of the above linked paper reading "Research Data Access Statement The data generated for this manuscript can be downloaded from Ref. [14], and the workflow used to analyse it from Ref. [15]. The analysis workflow used to analyse the open data at Ref. [12] is available from Ref. [16]."](./images/2410.19484_data.png) <!-- .element width="1000" -->

Data: [doi:10.5281/zenodo.13128505](https://doi.org/10.5281/zenodo.13128505)

Workflow: [doi:10.5281/zenodo.13128384](https://doi.org/10.5281/zenodo.13128384)

-

## Other examples from TELOS

- [Phys.Rev.D 110 (2024) 074504](https://doi.org/10.1103/PhysRevD.110.074504): [Data](https://doi.org/10.5281/zenodo.13349269), [Workflow](https://doi.org/10.5281/zenodo.13349298)
- [Phys.Rev.D 110 (2024) 074509](https://doi.org/10.1103/PhysRevD.110.074509): [Data](https://doi.org/10.5281/zenodo.11048346), [Workflow](https://doi.org/10.5281/zenodo.11048300)
- [Phys.Rev.D 109 (2024) 094517](https://doi.org/10.1103/PhysRevD.109.094517): [Data](https://doi.org/10.5281/zenodo.10932404), [Workflow](https://doi.org/10.5281/zenodo.10932408)
- [Phys.Rev.D 109 (2024) 094512](https://doi.org/10.1103/PhysRevD.109.094512): [Data](https://doi.org/10.5281/zenodo.10819721), [Workflow](https://doi.org/10.5281/zenodo.10929539)
- [Phys.Rev.D 108 (2023) 094508](https://doi.org/10.1103/PhysRevD.108.094508): [Data](https://doi.org/10.5281/zenodo.8136452), [Workflow](https://doi.org/10.5281/zenodo.8136514)
- [Phys.Lett.B 835 (2022) 137504](https://doi.org/10.1016/j.physletb.2022.137504) and [Phys.Rev.D 106 (2022) 094503](https://doi.org/10.1103/PhysRevD.106.094503): [Data](https://doi.org/10.5281/zenodo.6678411), [Workflow](https://doi.org/10.5281/zenodo.6685967)
- [Phys.Rev.D 106 (2022) 014501](https://doi.org/10.1103/PhysRevD.106.014501): [Data](https://doi.org/10.5281/zenodo.6637515), [Workflow](https://doi.org/10.5281/zenodo.6637743)

-

![Plot of M/M0 against Delta, showing blue and black points starting evenlt spaced, but merging pairwise at high Delta, leaving a single black ground state at 1.0.](./images/gg-plot.png)

---

# Summary

-

## Data

- Sharing data is good
  - Put a data release on Zenodo
  - Include your raw, unmodified data
  - Include final results, anything that's plotted or tabulated
  - Include metadata and other inputs to your analysis workflow
  - Cite the DOI in your paper

-

## Workflows

- Automate your workflows
  - Use plot styles
  - Output tables and definitions to `.tex`
  - Keep outputs in a single directory, linked into your LaTeX project
  - Snakemake is your friend
  - Use small components
  - Translate manual steps to data
- Share them once they're done
  - Use Zenodo
  - Cite the DOI in your paper
- Working reproducibly takes work but this pays off

-

## Further reading

- Lattice Virtual Academy lecture slides
  on Reproducibility and Open Science:
  https://edbennett.github.io/lava-ros-lectures/
- The TELOS Collaboration Approach
  to Reproducibility and Open Science
  [arXiv:2504.01876](https://arxiv.org/abs/2504.01876)

Notes:
I've only scratched the surface,
there's a lot more discussed in the notes above,
and likely plenty more things that aren't even on my radar.
