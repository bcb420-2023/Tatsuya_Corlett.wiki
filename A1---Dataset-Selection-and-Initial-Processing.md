## Objective
- Select a data series from GEO based on the criteria
- Clean the data and map to HUGO symbols
- Perform normalization

1) Place the notebook code in this repo and
2) link to the Notebook from your Journal

  - Time estimated: 8 h; taken 8 h;
  - Date started: 2023-02-02; completed: 2023-02-13

## Selecting a Dataset (Not included in the actual report)
1. native, healthy human cells
2. an "interesting" experiment - change in expression reflects some biological property (i.e. physiological response)
3. complete coverage (not just a small subset of genes)
4. high-quality experiments - with replicates; mature experimental platforms; best-practice procedures; not older than ten years

Based on these criteria, I looked for "prostate cancer" data (my grandpa died from prostate cancer)
```Python
if (!requireNamespace("BiocManager", quietly = TRUE)){
    install.packages("BiocManager")}
if (!requireNamespace("GEOmetadb", quietly = TRUE)){
    BiocManager::install("GEOmetadb")}
library("BiocManager")
library("GEOmetadb")

# pull the metadata
if(!file.exists('GEOmetadb.sqlite')) GEOmetadb::getSQLiteFile()

# get file info
file.info('GEOmetadb.sqlite')

# connect to database
con <- dbConnect(SQLite(),'GEOmetadb.sqlite')
```

Using the following prompts for dbGetQuery:
1. recent (2017-2022)
2. human
3. keywords "prostate cancer"
4. RNASeq
5. contains raw "counts" data

```Python
sql <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",
             " gse.submission_date,",
             " gse.supplementary_file",
             "FROM",
             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
             "WHERE",
             "  gse.submission_date > '2017-01-01' AND",
             "  gse.title LIKE '%prostate cancer%' AND", 
             "  gpl.organism LIKE '%Homo sapiens%' AND",
             "  gpl.technology LIKE '%high-throughput sequencing%' ",
             "  ORDER BY gse.submission_date DESC",sep=" ")
rs <- dbGetQuery(con,sql)
dim(rs)  # 338 hits

# select those with raw "counts"
counts_files <- rs$supplementary_file[grep(rs$supplementary_file,
                                           pattern = "count",ignore.case = TRUE)]
length(counts_files)  # 74 hits
```

I chose _GSE162564: Targeting p300/CBP axis in lethal prostate cancer_, and got an approval from the prof!

## Clean the data
1– Download the data
```Python
# make sure to have check.names = FALSE, otherwise R will "interpret" certain letters and change them
p300_CBP_exp = read.delim(fnames[1],header=TRUE, check.names = FALSE)
```
2 – Assess the data

- Compute overview statistics to assess data quality for the control and test conditions in your dataset
- e.g. how many samples in your data set?  how many genes?  How many genes lack identifiers? 

- All rows had distinct (no duplicate) ensembl IDs

3 – filter out low counts

- keep = rowSums(cpms >1) >=3

- 3 since we have 3 treatment samples & 3 controls

4 – check for outliers

- Removing outliers if one has well founded reasons to believe a measurement error has occurred.
- making a boxplot to see if there are outliers
- Only one of the treatment samples had outliers. The paper doesn't mention any instrument errors. 
- Do I have reasons to remove them?

5 – create a DGE list to simplify data object
- first make "samples" data frame to store cell_type and replicate relationship
- edgeR::DGEList(counts = filtered_data_matrix, group = samples$cell_type)
<img width="539" alt="Screen Shot 2023-02-12 at 23 18 22" src="https://user-images.githubusercontent.com/69564459/218369414-a3c3313b-b7ec-4a8c-b82e-b48083b1e871.png">

6 - Dispersion
- expected result

## Apply Normalization
- the distribution looks *mostly* normal
- d = edgeR::calcNormFactors(d)
- comparing the boxplots before & after normalization, you see that the medians are more aligned after normalization

## Interpret, and document
I made sure to follow the required format and rMarkdown tips.
The only question (out of curiosity) is why I got both NA and "" after ID-mapping.
What's the difference?

## Conclusion & Outlook
From the raw data, low-counts were removed but the outliers were kept. Normalizing the data led to better alignment of distributions. Not all ensembl IDs could be mapped to HUGO symbols, which meant about 10% (1,328 out of 15,790) of rows had to be removed.
The dataset is now ready for further analysis in assignement 2.

## Reference
From the bib file:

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