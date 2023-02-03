## Objective
- XXX
- XXX
1) Place the notebook code in this repo and
2) link to the Notebook from your Journal

  - Time estimated: X h; taken X h;
  - Date started: 2023-02-02; completed: 2023-02-XX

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

## Clean the data and map to HUGO symbols

## Apply Normalization

## Interpret, and document

## Results

## Conclusion & Outlook

## Reference