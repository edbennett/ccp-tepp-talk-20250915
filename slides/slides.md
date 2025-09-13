# History

-

[![Photograph of statues of Newton and Leibniz](./images/newton_leibniz.jpg) <!-- .element: width="1000px" -->](https://commons.wikimedia.org/wiki/File:Statues_of_Isaac_Newton_and_Gottfried_Leibniz.jpg)

Notes:
Two of the finest scientists of the 17th century.
Both claimed to have invented calculus.
Likely that they both did, independently.
But neither claim could be proven
because the culture was to be secretive about your work
so you could make money by teaching it to those who wanted to learn.

-

![Photograph of the Royal Society's premises in Crane Court](./images/rs.jpg) <!-- .element: width="700px" -->

Notes:
Around the same time,
the Royal Society gets going.
Motto: "Nullius in Verba" - don't take anyone's word for it.
Starts the first scientific journal,
and promotes the philosophy that for your work to be recognised,
you must publish it,
in such a way that anyone can reproduce and understand it.

-

Process $\rightarrow$ Data $\rightarrow$ Analysis $\rightarrow$ Results

Notes:
The form of a paper was supposed to be this:
you explain what you did,
show what data that gave you,
show what you did to the data,
and then present the results of that process.
Simple,
logical,
and in principle anyone skilled in the art could follow it to reproduce you work.

-

![Photograph of a supercomputer](./images/supercomputer.jpg) <!-- .element: width="1200px" -->

Notes:
This was pretty successful for a few hundred years,
creating science as we know it.
Then in the twentieth century,
we taught sand how to think and gave it anxiety.
Great:
we now have (in principle) fully deterministic machines,
so we can share the exact set of steps,
and they can be reproduced precisely,
without the possibility of human error.

-

![Screen shot of a lot of code in very small font, filling the screen](./images/lots_of_code.png) <!-- .element: width="1800px" -->

Notes:
Unfortunately,
the length of instructions is longer than a typical paper,
even before you include the code of others that you're building on top of.

-

Process $\rightarrow$ ⬛ $\rightarrow$ 🪄 $\rightarrow$ ✨Results✨

Notes:
This,
and some early missteps like
"treating the computer like a piece of lab equipment",
meant that adopting computers actually reduce reproducibility
rather than improved it.

-

# Definitions

-

## Reproducibility

<span class="fragment fade-in" data-fragment-index="1">Same data</span>
<span class="fragment fade-in" data-fragment-index="2">$+$ same analysis</span>
<span class="fragment fade-in" data-fragment-index="3">$\rightarrow$ Same results</span>

<span class="fragment fade-in" data-fragment-index="4">(from [The Turing Way project](https://the-turing-way.netlify.app/reproducible-research/overview/overview-definitions.html))</span>

Notes:
Reproducibility is when you can take the same data,
run the same analysis on it,
and get the same results out at the end.
This sounds trivial&mdash;if
we can't satisfy this requirement,
are we doing science?
All of science is built on the idea
that we can stand on the shoulders of giants;
if those giants change shape depending on who looks at them,
then we are building on quicksand.

-

## Replicability

New data $+$ same analysis $\rightarrow$ Same results

<br>

## Robustness

Same data $+$ new analysis $\rightarrow$ Same results

Notes:
If we don't have reproducibility,
then these are right out.

-

## Open Science

The movement to make all research accessible to all levels of society.

![Papers](images/paper.jpg) <!-- .element width="200px" -->&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[![Experimental Samples](images/test_tube.jpg) <!-- .element width="200px" -->](https://www.publicdomainpictures.net/en/view-image.php?image=302908&picture=filling-up-the-test-tube)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Code](images/photo_of_code.jpg) <!-- .element width="200px" --> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![Data](images/photo_of_data.jpg) <!-- .element width="200px" -->

Notes:
In some sense,
this will always be an unachievable ideal to be strived towards.
The more of society we make our data accessible to,
the more overhead costs pile up.
Try making a petabyte of data downloadable to anyone on the internet
without a business model to pay for the bandwidth and long-term fast storage.

-

## [FAIR](https://www.go-fair.org/fair-principles/)

Data and software should be:

- **F**indable
- **A**ccessible
- **I**nteroperable
- **R**eusable

Notes:
Each of these terms has more detailed definitions;
see the [FAIR Principles](https://www.go-fair.org/fair-principles/).

---

# Modest proposals

-

## Croucher’s law

*“I am an idiot and I will make mistakes”*

&mdash;[Mike Croucher](https://mikecroucher.github.io/MLPM_talk/)

Notes:
Human error is inevitable.
We should plan for it,
rather than hope it doesn't affect us.

-

<div style="position: inline-block; float: left; width: 49%;">

![Photograph of CMS end-cap](./images/cms.jpg) <!-- .element width="40%" -->

$\downarrow$

![Photograph of a laptop](./images/laptop1.png) <!-- .element width="30%" -->

$\downarrow$

125.35 ± 0.15 GeV

</div>

<div style="position: inline-block; float: right; width: 49%; margin-bottom: 6.6px;">

![Photograph of ATLAS calorimeter](./images/atlas.jpg) <!-- .element width="40%" -->

$\downarrow$

![Photograph of a laptop](./images/laptop2.png) <!-- .element width="28%" -->

$\downarrow$

125.11 ± 0.11 GeV

</div>

<div class="fragment" style="font-size: 24px;">

[ATLAS image: Maximilien Brice, CERN • CC BY 4.0](https://commons.wikimedia.org/wiki/File:Installing_the_ATLAS_Calorimeter_-_edit1.jpg)

</div>

Notes:
One way to deal with this is to build and analyse everything twice,
independently.
This is a good approach if you need to control for other factors as well,
but doesn't immediately deal with what happens if two results differ,
not does it lend confidence in work
where there aren't sufficient resources for a second independent team.

-

![Comic exhorting us to "automate ALL the things"](./images/automate.png)

(with apologies to [Hyperbole and a Half](https://hyperboleandahalf.blogspot.com))

Notes:
This doesn't bypass human error,
but does make it more detectable and auditable.
We fix an error once,
then it doesn't happen again
(at least for that workflow).
We miss an error,
someone else can spot later exactly where we went wrong.

-

[![Title block of a document entitled "The TELOS Collaboration Approach to Reproducibility and
Open Science"](./images/guidance.png) <!-- .element height="500px" -->](https://arxiv.org/abs/2504.01876)

[![GitHub logo](./images/github.svg) <!-- .element height="48px" style="vertical-align: -24px; margin-right: 12px;" --> telos-collaboration/strategy](https://github.com/telos-collaboration/strategy) • [arXiv:2504.01876](https://arxiv.org/abs/2504.01876)

Notes:
It's good to refer to what other groups are doing,
and to discipline-specific guidance where it's available.
For those working in lattice,
our collaboration has documented its approach
and made the guide available online.
The working document is on GitHub;
suggestions for improvement are welcome.

-

![Icon of a hand crossed out with a "no" symbol](./images/no-touchy.svg) <!-- .element width="600px" -->

Notes:
Like a complex machine,
any manual intervention in the process is likely to cause danger,
in this case to the reproducibility and trustworthiness of the work.
Resist the urge to manually modify raw data files,
and keep input data in read-only directories that the workflow cannot modify.
More generally,
automation and sharing of analysis workflows
cannot completely protect against people acting in bad faith;
it can only increase trust in the process
and enable understanding by others.

-

![Papers](./images/paper.jpg) <!-- .element width="100px"  vertical-align="middle" --> ![right arrow](./images/arrow.svg) ![DOI](./images/doi.svg) <!-- .element width="100px"  vertical-align="text-middle" -->

![Code](./images/photo_of_code.jpg) <!-- .element width="100px"  vertical-align="text-middle" --> <span class="fragment fade-in" data-fragment-index="1"> ![right arrow](./images/arrow.svg) ![DOI](./images/doi.svg) <!-- .element width="100px" vertical-align="text-middle" --></span>

![Data](./images/photo_of_data.jpg) <!-- .element width="100px"  vertical-align="text-middle" --> <span class="fragment fade-in" data-fragment-index="1"> ![right arrow](./images/arrow.svg) ![DOI](./images/doi.svg) <!-- .element width="100px"  vertical-align="text-middle" --></span>

Notes:
You already get DOIs for your papers,
both from the arXiv and from the journal.
You can do the same thing for your data and the software workflows that process them.

-

![Snakemake logo](./images/snakemake.svg) <!-- .element width="100px" -->

![Graph of a large number of inputs flowing into a decreasing number of outputs across five rows](./images/dwf-dag.svg) <!-- .element width="800px" -->

Notes:
But how do we automate a workflow to be sharable,
so anyone can run it and get the same output?
Workflow managers can help with this.
Snakemake is an example of such a workflow manager.
By defining a series of rules,
each of which translates specified types of input to specified types of output,
you can build up a workflow that takes in your raw data
and outputs the files you want to publish.

-

~~~ snakemake
plot_styles = "styles/paper.mplstyle"

rule mpcac:
    input:
        data="raw_data/correlators.h5",
        script="src/fit_mpcac.py",
    output:
        data="intermediary_data/{ensemble}/mpcac.json",
        eff_mass_plot="intermediary_data/{ensemble}/mpcac_effmass.pdf",
    conda:
        "envs/fitting.yml"
    shell:
        (
            "python {input.script} {input.data} --output_data {output.data} "
            "--plot_file {output.eff_mass_plot} --plot_styles {plot_styles}"
        )
~~~
<!-- .element style="height: 420px;" -->

~~~ shellsession
snakemake --cores 1 --use-conda intermediary_data/Nf2DB4M2/mpcac.json
~~~

Notes:
In Snakemake,
for each piece of functionality in your workflow,
like "fit a correlator"
or "plot a graph",
you define a rule explaining what inputs it takes,
what outputs it gives back,
and how to run it.
When you ask for a file,
Snakemake works out what rule to run, and runs it.

-

~~~ snakemake
rule all:
    input:
        "assets/plots/mpcac_scan.pdf",


rule mpcac_scan_plot:
    input:
        data=expand("intermediary_data/{ensemble}/mpcac.json", ensemble=ensembles),
        script="src/plot_mpcac.py",
    output:
        plot="assets/plots/mpcac_scan.pdf",
    conda:
        "envs/plotting.yml"
    shell:
        (
            "python {input.script} {input.data} "
            "--plot_file {output.plot} --plot_styles {plot_styles}"
        )
~~~
<!-- .element style="height: 480px;" -->

~~~ shellsession
snakemake --cores 6 --use-conda
~~~

Notes:
If you don't specify a file to build,
Snakemake looks at the first rule in the file
(similarly to `make`),
which is conventionally called `all`.
When you ask for a file that depends on many other files,
Snakemake builds a directed acyclic graph
(DAG)
of the steps needed to achieve it,
and then runs all of the needed steps.
It can use multiple CPU cores to achieve this;
it can also farm work out to clusters.

-

![Plot with default matplotlib style](./images/matplotlib-plot-default.svg) <!-- .element height="300px" -->

![Plot styled to look like in a paper](./images/matplotlib-plot-paper.svg) <!-- .element height="300px" class="fragment" -->
![Plot styled to have a dark background](./images/matplotlib-plot-dark.svg) <!-- .element height="300px" class="fragment" -->

Notes:
Here's a plot in the default Matplotlib plot style.
What if we want it to be more consistent with our paper
[click]
or look good on a presentation with a dark background?
[click]

-

<div style="float: left; width: 700px">

```python
$ head plot_script.py
import matplotlib.pyplot as plt

plt.rcParams["figure.figsize"] = (7, 4)
plt.rcParams["font.size"] = 16
plt.rcParams["axes.labelsize"] = 16
plt.rcParams["legend.fontsize"] = 16
plt.rcParams["lines.markersize"] = 2.0
plt.rcParams["lines.linewidth"] = 0.8
plt.rcParams["lines.markeredgewidth"] = 0.8
plt.rcParams["font.family"] = "lmodern"
plt.rcParams["text.usetex"] = True
plt.rcParams["errorbar.capsize"] = 2
```

</div>

<div style="float: right; width: 500px;" class="fragment">

```python
$ head paper.mplstyle
figure.figsize: 7, 4
font.size: 16
axes.labelsize: 16
legend.fontsize: 16
lines.markersize: 2.0
lines.linewidth: 0.8
lines.markeredgewidth: 0.8
font.family: lmodern
text.usetex: True
errorbar.capsize: 2

$ head plot_script.py
import matplotlib.pyplot as plt
plt.style.use("./paper.mplstyle")
```

</div>

Notes:
One way to achieve this would be 
to manually specify the sequence of formatting options
in each Python script,
or write a helper function to do this.
[click]
But a function to do this is already built into Matplotlib:
you can define a style file containing all your preferences,
and load it in one line each time you plot.
You don't have to use Matplotlib of course;
similar functionality is built into most plotting tools.
The important thing is that you are not manually massaging data.

-

<pre>
Ensemble M1:
mass: 3.1415 ± 0.0926
decay constant: 5.35897 ± 0.00932
Ensemble M2:
mass: 3.84626 ± 0.04338
decay constant: 3.27950 ± 0.00288
Ensemble M3:
mass: 4.1971 ± 0.6939
decay constant: 9.3751 ± 0.0582
Ensemble M4:
mass: 0.97494 ± 0.04592
decay constant: 3.078 ± 0.164
</pre>

</div>

$\downarrow$

<div>

<table>
<tr><th>Ensemble</th><th>$m$</th><th>$f$</th></tr>
<tr><td>M1</td><td><span class="fragment">0.3142(93)</span></td><td><span class="fragment">5.3590(93)</span></td></tr>
<tr><td>M2</td><td><span class="fragment">3.846(43)</span></td><td><span class="fragment">3.2795(29)</span></td></tr>
<tr><td>M3</td><td><span class="fragment">4.20(69)</span></td><td><span class="fragment">9.375(58)</span></td></tr>
<tr><td>M4</td><td><span class="fragment">0.975(46)</span></td><td><span class="fragment">3.08(16)</span></td></tr>
</table>

</div>

Notes:
What about tables?
In a manual workflow,
you might consider transcribing number by hand into your LaTeX documents
from a log file like the one at the top,
or you might drag a CSV file into a table generator,
and copy and paste the result into your paper.
But there's a more automated, reproducible way to do this too.

-

```python
df.to_latex("assets/tables/table1.tex")
```

$\downarrow$

```tex
\begin{table}
    \caption{A spectrum.}
    \input{assets/tables/table1.tex}
\end{table}
```

Notes:
Your code can output a LaTeX file directly,
and the resulting file can be read in from your paper.

-

<div class="r-stack" style="float: left;">

![A paper extract with the text "We find that $g_\mu = 0.0314(15)."](./images/implausible-result.svg) <!-- .element class="fragment fade-out" data-fragment-index="3" width="450px" -->

![A paper extract with the text "We find that $g_\mu = 0.0271(82)."](./images/different-implausible-result.svg) <!-- .element class="fragment current-visible" data-fragment-index="3" width="450px" -->

</div>

<div style="float: right;">

<div class="r-stack" style="width: 600px;">

```tex
\newcommand \gmuResultFinal 0.0314(15)
```
<!-- .element class="fragment current-visible" data-fragment-index="2" -->

```tex
\newcommand \gmuResultFinal 0.0271(82)
```
<!-- .element class="fragment current-visible" data-fragment-index="3" -->

</div>

$\downarrow$ <!-- .element class="fragment" data-fragment-index="2" -->

```tex
\input{definitions.tex}

\begin{document}
We find that $g_\mu = \gmuResultFinal$.
```
<!-- .element class="fragment" data-fragment-index="2" -->


Notes:
We can take this a step further.
Frequently we want to quote numbers in the text of our documents.
Since these numbers will usually be the result of our analysis workflow,
we'd prefer if they could be generated automatically.
In particular,
if you quote many numbers in the text,
or quote one number in many places,
it can be challenging to keep them all consistent by hand
as the analysis is updated.
Similarly to tables,
we output a `.tex` file,
[click]
but in this case we use `\newcommand` to define a macro
that we can use wherever we want to quote a particular number.
When the workflow is re-run,
[click]
updating the `.tex` file will update the numbers everywhere they are used.

---

## Conclusions

Automating and sharing your workflows

- brings us closer to the ideals forming the basis of the scientific method
- helps others to understand and build on your work
- is not free, but has high benefit:cost
- is easier when making use of guidance
