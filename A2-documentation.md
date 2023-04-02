## Objective
- perform differential expression analysis
- perform Thresholded over-representation analysis

1) Place the notebook code in this repo and
2) link to the Notebook from your Journal
3) create a figures directory in your repo; make sure all references to the figures are relative in your Rmarkdown notebook

  - Time estimated: 8 h; taken 10 h;
  - Date started: 2023-03-03; completed: 2023-03-12

## Differential Gene Expression
EdgeR seemed more simple, so I chose that over limma.
Luckily, the dataset I chose shows a very clear distinction between treatment vs. control samples.
<img width="631" alt="Screen Shot 2023-03-11 at 22 54 27" src="https://user-images.githubusercontent.com/69564459/224523377-a92ffc63-4bdd-4ea7-86f1-74ef8d42fa77.png">

## Thresholded over-representation analysis
Using g:Profiler.
I tried adjusting the parameters (e.g. P-value, FDR, term size) but I could not get the GO terms from the original paper.
In the original paper, they used MSigDB. Maybe if I use their service I'll get a similar set of GO terms. However, I would have assumed
I could get similar terms regardless of which tool / annotation database I use.

## Interpretation

Also, looking specifically at genes related to the AR pathway (should be downregulated in CCS147 treatment), more of these AR genes showed up in the list of UPregulated genes with CCS147 treatment. This seems to contradict the original study, and it is unclear how this happened. 

P.S. this was because the model compared Control vs. treatment, not Treatment vs. control. The direction was the opposite!
So the results were totally expected

## Conclusion
I was not able to obtain the expected result. Hopefully I can figure out what happened before A3.


P.S. yes I sorted it out

## Reference
From A2:
@article{detargeting,
  title={Targeting p300/CBP in lethal prostate cancer.},
  author={de Bono, Johann S. et al.},
  journal={Cancer Discov},
  volume={11},
  number={5},
  pages={1118--1137},
  year={2021},
  publisher={AACR}
}

@article{gProfiler,
  title={g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update).},
  author={Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo.},
  journal={Nucleic Acids Research},
  year={2019},
  publisher={doi:10.1093/nar/gkz369}
}


@article{androgen,
  title={	
Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles.},
  author={Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, et al.},
  journal={Proceedings of the National Academy of Sciences of the United States of America},
  volume={102},
  number={43},
  pages={15545–-50},
  year={2005},
  publisher={https://www.gsea-msigdb.org/gsea/msigdb/human/geneset/HALLMARK_ANDROGEN_RESPONSE.html}
}


