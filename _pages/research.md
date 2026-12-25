---
layout: single
title: "Research"
permalink: /research/
author_profile: true
redirect_from:
  - /portfolio/
---


<div class="section-index" aria-label="Research projects">
  <a href="#taxus-arils"><em>Taxus</em> arils</a>
  <a href="#nybg-podostemum"><em>Podostemum</em> development</a>
  <a href="#nlr-evolution">NLR evolution</a>
  <a href="#conservation-genomics">Conservation genomics</a>
  <a href="#nlr-expression">NLR expression</a>
  <a href="#additional-research">Additional research</a>
</div>

<section class="research-project" markdown="1">

## Gene expression during aril development in *Taxus*
{: #taxus-arils }

<p class="entry-meta">New York Botanical Garden (NYBG) · Project planning · December 2026–present<br>Advisor: <a href="https://cezumajo.github.io/">Cecilia Zumajo</a></p>

{% include research-figure.html id="taxus" %}

Which genes help form the fleshy tissue that partly surrounds a yew seed? I am planning a comparative study of aril development in *Taxus baccata* and *Taxus mairei*.

I plan to compare RNA-seq data from green arils, leaves and pollen in *T. baccata*, then examine how the corresponding genes change in activity as arils mature in *T. mairei*.

**Methods** · RNA-seq · Comparative transcriptomics

</section>

<section class="research-project" markdown="1">

## Organ identity and gene expression in *Podostemum ceratophyllum*
{: #nybg-podostemum }

<p class="entry-meta">New York Botanical Garden (NYBG) · May–December 2026<br>Advisor: <a href="https://cezumajo.github.io/">Cecilia Zumajo</a></p>

{% include research-figure.html id="podostemum" %}

Do the roots of this aquatic plant express genes typical of shoot tips? I assembled a reference transcriptome and compared roots with all remaining tissues from plants collected by Cecilia Zumajo. I found **5,069 differentially expressed genes** across six RNA-seq libraries. Each set of three libraries came from a single pool of tissue, so the comparison describes this collection of plants.

The shoot meristem marker *STM* was more highly expressed in roots (3.09 vs. 0.37 TPM). The root development marker *SCR* showed the opposite pattern. I found no overall enrichment of shoot meristem markers among genes expressed more strongly in roots. The *STM* result alone cannot establish shoot identity.

In a related species, *Cladopus chinensis*, both copies of *STM* showed higher expression in shoots. A separate analysis of 19 plant genomes estimated that gene families expanded and contracted about **1.8 times as fast** in aquatic lineages as in terrestrial lineages.

**Methods** · RNA-seq · Trinity · Differential expression · Phylogenetics · OrthoFinder · CAFE 5

</section>

<section class="research-project" markdown="1">

## NLR gene-family evolution in gymnosperms
{: #nlr-evolution }

<p class="entry-meta">Independent researcher · Beijing Forestry University · March 2023–present<br>Advisor: Pingli Liu</p>

{% include research-figure.html id="gymnosperms" %}

I classified NLR immune receptors across **36 gymnosperm genomes** by domain architecture and reconstructed phylogenies under alternative classifications. The analyses address long-branch attraction and incorporate angiosperm and algal sequences.

In these phylogenetic analyses, I resolved a large, strongly supported lineage outside the canonical TNL, RNL, and CNL classes, positioned between the TNL and non-TNL clades. I also mapped NLR loci and gene clusters, observed concentration on a single chromosome in multiple gymnosperm species, and tested chromosome-level enrichment.

I have finished the analyses and am writing the first draft of the [research paper]({{ "/publications/#manuscripts" | relative_url }}). I am also revising the first draft of a separate review on the evolution and engineering of plant NLRs.

**Methods** · Domain-architecture classification · Phylogenetics · Gene-family analysis · Chromosomal mapping · Enrichment analysis

</section>

<section class="research-project" markdown="1">

## Population genomics of *Tetracentron sinense*
{: #conservation-genomics }

<p class="entry-meta">Team member · Beijing Forestry University · February 2022–March 2025<br>Advisor: Pingli Liu</p>

{% include research-figure.html id="tetracentron" %}

I analyzed population structure from genome-wide resequencing data using PCA and ADMIXTURE to characterize genetic differentiation and ancestry patterns in *Tetracentron sinense*.

I estimated nucleotide diversity (π), Watterson's θ, and population differentiation (FST) to compare variation within and among populations and inform conservation-genomic interpretation. I created, revised, and assembled all figures for the research manuscript in R and Adobe Illustrator, integrating analysis outputs into publication-ready visualizations.

**Methods** · Whole-genome resequencing · PCA · ADMIXTURE · Population-genetic statistics · R · Adobe Illustrator

[Read the related publications →]({{ '/publications/' | relative_url }})

</section>

<section class="research-project" markdown="1">

## RNA-seq analysis of NLR expression in *Pinus tabuliformis*
{: #nlr-expression }

<p class="entry-meta">Course project · Applied Genomics, New York University · Spring 2026<br>Instructor: Manpreet Katari</p>

{% include research-figure.html id="pinus" %}

I re-analyzed a public, **12-sample** time-course RNA-seq dataset of *Pinus tabuliformis* infected by pine wood nematode, using a curated catalogue of **661 NLR genes**, Salmon/tximport, and DESeq2 likelihood-ratio testing.

I examined class-specific temporal expression with Mfuzz and WGCNA while accounting for module-size effects. Exploratory co-expression and promoter-motif analyses helped prioritize candidate NLRs and transcription-factor families. I documented the workflow in R Markdown and produced figures, tables, and an interactive Shiny dashboard.

**Methods** · RNA-seq · Salmon/tximport · DESeq2 · Mfuzz · WGCNA · R Markdown · Shiny

</section>

## Additional research
{: #additional-research }

### Functional analysis of very small introns in plants

<p class="entry-meta">Team member · Beijing Forestry University · December 2022–June 2023<br>Advisor: Hongbo Gao</p>

I reviewed intron splicing and evolution, performed primer design, RT-PCR, and gel electrophoresis to investigate minimum intron length and splicing accuracy, and used Python for data processing and figure preparation.

### Cold-stress physiology in Daurian ground squirrel

<p class="entry-meta">Team lead · Beijing Forestry University · September 2021–May 2022<br>Advisor: Qiang Weng</p>

I led a four-member team studying cold-induced mitochondrial adaptation. I designed assays for mitochondrial abundance and oxidative-stress markers, coordinated troubleshooting, and presented results in a team report and presentation.

## Image references
{: #image-references }

<ol class="research-image-references">
{% for figure in site.data.research_figures %}
  <li id="ref-{{ figure.ref }}">{{ figure.authors }} ({{ figure.year }}). {{ figure.title }}
    {% if figure.source_url %}<a href="{{ figure.source_url }}">{{ figure.source }}</a> · <a href="{{ figure.license_url }}">{{ figure.license }}</a>
    {% else %}<em>{{ figure.journal }}</em>, {{ figure.volume }}, {{ figure.pages }}. <a href="https://doi.org/{{ figure.doi }}">doi:{{ figure.doi }}</a>{% endif %}</li>
{% endfor %}
</ol>
