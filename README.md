# Semantic Scholar Tutorial: Finding Chest X-ray Foundation Models for Tuberculosis

## What This Tutorial Covers

[Semantic Scholar](https://www.semanticscholar.org/) is a free, AI-powered academic search engine built by the Allen Institute for AI (AI2). This tutorial shows two ways to use it:  

1. **The web app**, for quick searching and reading one sentence *TLDR* summaries.  
2. **The Academic Graph API from R**, for search you can save, repeat, and analyze.  

The worked example is a real literature task: finding **chest X-ray foundation models that can be adapted to predict progression from early tuberculosis (TB)**. 

By the end of this tutorial, you will be able to: 

- Produce a ranked table of candidate papers  
- Produce AI-generated summaries for select papers  
- List follow-up papers to a relevant paper of your choice  
- Produce a list of recommended recent papers relevant to a research topic  

Everything here was run in *December 2026*. Semantic Scholar is updated continuously, so your results may differ slightly from mine.  

## Setup  

### 1. Web App (No Installation Required)  

Go to [Semantic Scholar](https://www.semanticscholar.org/). You can search without an account. A free account (sign in with Google or an institutional login) adds a personal library and research feeds, which are used in *Part A, Step 4*.  

### 2. R Packages 

The API part uses four common R packages. Install any you are missing: 

```r
install.packages(c("httr","jsonlite","dplyr","ggplot2"))
```

```r
library(httr)       # Sends requests to the API
library (jsonlite)  # Coverts the JSON the API returns into R data frames
library(dplyr)      # Data manipulation
library(ggplot2)    # Plotting 
```

### 3. API Key (Optional but Recommended) 

The PAI works without a key, but all users without a key share one pool of requests, so you will often receive a `Too Many Requests` error. A free personal key give you your own limit of 1 request per second.  

1. Request a key with [this form](https://www.semanticscholar.org/product/api#api-key-form). The key arrive in your email.  
2. Store it in your `.Renvrion` file so it never appears in your code. Run `file.edit("~/.Renviron")` (or open `~/.Renviron` in a text editor) and add this line, then restart R:  

```
S2_API_KEY=paste_your_key_here
# Make sure to have a blank line after
```

3. **NEVER POST YOUR KEY**. If your `.Renviron` is inside your project folder, add it to your `.gitignore` before you commit anything!  
4. After adding the key to `.Renviron`, restart R (Session > Restart R). To confirm the key has loaded, run the line below. This should return `TRUE`.  

```r
nzchar(Sys.getenv("S2_API_KEY"))
```

The code below reads the key with `Sys.getenv("S2_API_KEY")`. If no key is set, it still runs, just much more slowly.  

### 4. A Helper Function  

Every API call in this tutorial goes through one small function that does three things: 

1. Attaches the key, if you have one
2. Waits and retries when the API say it is busy 
3. Converts the JSON response into R objects  

```r
s2_request <- function(path, query = list(), body = NULL,
                       base = "https://api.semanticscholar.org/graph/v1/") {
  url <- paste0(base, path)

  # Attach the API key as a header only if one is stored
  key    <- Sys.getenv("S2_API_KEY")
  config <- if (nzchar(key)) add_headers("x-api-key" = key) else list()

  # Try up to 10 times, waiting longer after each "429 Too Many Requests"
  for (attempt in 1:10) {
    resp <- if (is.null(body)) {
      GET(url, query = query, config = config)
    } else {
      POST(url, query = query, body = body, encode = "json", config = config)
    }
    if (status_code(resp) != 429) break
    Sys.sleep(3 * attempt)
  }

  stop_for_status(resp)  # stop with a clear message on any other error
  Sys.sleep(1.1)         # stay under the limit of 1 request per second

  # flatten = TRUE turns nested fields such as tldr$text into columns like tldr.text
  fromJSON(content(resp, as = "text", encoding = "UTF-8"), flatten = TRUE)
}
```



## Part A: Worked Example in the Web App 

**Goal**: get a first look at the literature on the chest X-ray foundation models for TB.  

### Step 1: Search 

Type "chest X-ray foundation model tuberculosis" into the search bar and press `Enter`. Use keywords, not a full question, because Semantic Scholar matches the words in your query against titles, abstracts, and author names.  

![](tutorialFigs/PAS1.png)

### Step 2: Filter and Sort  

Above the results, set **Date Range** to the last five years, because foundation models are recent. Then try changing **Sort by Relevance** to **Sort by Citation Count** to see the most established papers first.  

![](tutorialFigs/PAS2.png)

### Step 3: Read the TLDRs

Under many results, there is a line labeled **TLDR**. This is a one-sentence summary written by a language model, not by the authors. Use it to decide quickly which papers are worth opening.  

![](tutorialFigs/PAS3.png)

### Step 4: Open a Paper Page 

Select any of the papers in the search and click on its title. The paper page shows the abstract, the number of citations, how many of those are **Highly Influential Citations**, and tabs for **Citations**, **References**, and **Related Papers**. Click **Save to Library** to keep the paper and to train your research feed. (NOTE: this feature requires an account)

![](tutorialFigs/PAS4.png)

### Step 5: Follow the Citations 

On the **Citations** tab, type "tuberculosis" in the search box within that tab. This shows only the later papers that cite this one and mention TB, which is a fast way to see whether a general chest X-ray model has already been tested on TB. 

![](tutorialFigs/PAS5.png)

The web app is great for exploring, but nothing you have done is easy to repeat and can be saved, unless you have an account. Part B repeats this same task in R. 

## Part B: Worked Example with the API in R

### Step 1: Search for Papers 

The `paper/search` endpoint is the same as the search on the website. The `fields` argument lists exactly which pieces of information to return. Asking only for what you need keeps the response small.  

```r 
search <- s2_request(
  "paper/search",
  query = list(
    query  = "chest X-ray foundation model tuberculosis",
    year   = "2021-",   # 2021 to present
    limit  = 100,       # the maximum per request
    fields = "title,year,venue,citationCount,influentialCitationCount,tldr,externalIds"
  )
)

search$total          # how many papers matched in total
papers <- search$data # the first 100, as a data frame
```

The API returns a list. `search$total` is the approximate number of matches to your search query, and `search$data` holds the papers and the `fields` you requested. Because of the `flatten = TRUE` parameter in the `s2_request()` function, the nested TLDR appears as the column `tldr.text` and the DOI as `externalIds.DOI`.  

![](tutorialFigs/PBS1.png)

### Step 2: Read the AI-Generated Summaries 

The `tldr.text` column holds the one-sentence summary for each paper. Not every paper has one, so missing values (`NA`) are expected.  

```r
# If no paper in the results has a TLDR, the column will not exist, so add it
if (!"tldr.text" %in% names(papers)) papers$tldr.text <- NA_character_
```

![](tutorialFigs/PBS2.png)

### Step 3: Rank the Candidates 

Relevance order is a starting point. To find the papers the field has been built on, sort by **influential citations**. Semantic scholar counts a citation as influential when the citing paper leans on the cited one hevaily, for example by citing it several times.  

```r
candidates <- papers %>%
  arrange(desc(influentialCitationCount), desc(citationCount)) %>%
  select(title, year, citationCount, influentialCitationCount, externalIds.DOI)
```

![](tutorialFigs/PBS3.png)

A quick plot shows how recent this literature is:  

```r
ggplot(papers, aes(x = factor(year))) +
  geom_bar(fill = "steelblue") +
  labs(x = "Publication year", y = "Number of papers",
       title = "Publication year of the 100 most relevant results",
       subtitle = "Query: chest X-ray foundation model tuberculosis") +
  theme_minimal()
```

![](tutorialFigs/PBS3B.png)

### Step 4: Look Up One Model in Detail 

Suppose one candidate is Google's CXR Foundation model, described in Sellergren et al. (2022), *Radiology*. You can fetch a single paper with its DOI by putting `DOI:` in front of it. PubMed IDs (`PMID:`) and arXiv IDs (`ARXIV:`) work the same way. 

```r 
seed_id <- "DOI:10.1148/radiol.212482"

seed <- s2_request(
  paste0("paper/", seed_id),
  query = list(fields = "title,year,venue,abstract,citationCount,influentialCitationCount,tldr")
)

seed$title
seed$citationCount
seed$tldr$text
```

```
> seed$title
[1] "Simplified Transfer Learning for Chest Radiography Models Using Less Data."
> seed$citationCount
[1] 83
> seed$tldr$text
[1] "Supervised contrastive learning enabled performance comparable to state-of-the-art deep learning models in multiple clinical tasks by using as few as 45 images and is a promising method for predictive modeling with use of small data sets and for predicting outcomes in shifting patient populations."
```

You can **check the TLDR summary**, by comparing the output of `seed$tldr$text` with the abstract `seed$abstract`. The TLDR is machine-written and can leave out or mis-state the main results, so it is important to do this.  

```
> seed$abstract
[1] "Background Developing deep learning models for radiology requires large data sets and substantial computational resources. Data set size limitations can be further exacerbated by distribution shifts, such as rapid changes in patient populations and standard of care during the COVID-19 pandemic. A common partial mitigation is transfer learning by pretraining a \"generic network\" on a large nonmedical data set and then fine-tuning on a task-specific radiology data set. Purpose To reduce data set size requirements for chest radiography deep learning models by using an advanced machine learning approach (supervised contrastive [SupCon] learning) to generate chest radiography networks. Materials and Methods SupCon helped generate chest radiography networks from 821 544 chest radiographs from India and the United States. The chest radiography networks were used as a starting point for further machine learning model development for 10 prediction tasks (eg, airspace opacity, fracture, tuberculosis, and COVID-19 outcomes) by using five data sets comprising 684 955 chest radiographs from India, the United States, and China. Three model development setups were tested (linear classifier, nonlinear classifier, and fine-tuning the full network) with different data set sizes from eight to 85. Results Across a majority of tasks, compared with transfer learning from a nonmedical data set, SupCon reduced label requirements up to 688-fold and improved the area under the receiver operating characteristic curve (AUC) at matching data set sizes. At the extreme low-data regimen, training small nonlinear models by using only 45 chest radiographs yielded an AUC of 0.95 (noninferior to radiologist performance) in classifying microbiology-confirmed tuberculosis in external validation. At a more moderate data regimen, training small nonlinear models by using only 528 chest radiographs yielded an AUC of 0.75 in predicting severe COVID-19 outcomes. Conclusion Supervised contrastive learnin ... <truncated>
```

### Step 5: Find the Follow-Up Papers that Mention TB  

The `citations` endpoint returns every paper that cites the seed paper. Each row has an `isInfluential` flag and the details of the citing paper. Filtering those for "tubercul" (matches *tubcerulosis* and *tubcerulous*) shows who has already tried this model on TB.  

```r
cites <- s2_request(
  paste0("paper/", seed_id, "/citations"),
  query = list(fields = "title,abstract,year,citationCount,isInfluential",
               limit  = 1000)
)$data

nrow(cites)  # number of citing papers returned

tb_cites <- cites %>%
  filter(grepl("tubercul",
               paste(citingPaper.title, citingPaper.abstract),
               ignore.case = TRUE)) %>%
  arrange(desc(citingPaper.citationCount)) %>%
  select(citingPaper.title, citingPaper.year,
         citingPaper.citationCount, isInfluential)
```

![](tutorialFigs/PBS5.png)

### Step 6: Get Recommendations for New Papers

The Recommendations API provides you with papers based on papers you like or do not like. It compares the papers' SPECTER embeddings, which are numeric summaries of each title and abstract. This endpoint has a different base URL and uses a POST request, because the list of papers is sent in the request body.  

```r
recs <- s2_request(
  "papers",
  base  = "https://api.semanticscholar.org/recommendations/v1/",
  query = list(fields = "title,year,publicationDate,citationCount", limit = 10),
  body  = list(
    positivePaperIds = list(seed_id),  # list() keeps this a JSON array
    negativePaperIds = list()
  )
)$recommendedPapers
```

![](tutorialFigs/PBS6.png)

You can add more papers to `positivePaperIds` to sharpen the recommendations (e.g., the TB papers found in step 5).

### Step 7: Save Your Results

```r
write.csv(candidates,
          paste0("cxr_tb_candidates_", Sys.Date(), ".csv"),
          row.names = FALSE)
```

![](tutorialFigs/PBS7.png)

## Tips and Pitfalls

- **Search Keywords, Not Questions**: `chest X-ray foundation model tuberculosis` works. "Which foundation model is best for TB?" does not, because the search matches words and does not answer questions.  
- **Always pass `fields`**: The API only returns the paper ID and title by default, so you should always specificy the fields you would like.  
- **TLDRs are Machine Written**: TLDRs should only be used for triage, and you should not rely on them for key findings. Always rely on abstracts and the paper itself for key findings, and do not cite papers based on their TLDRs alone.  
- **Recommendations are recept papers only**: The recommendations API draws from papers published in roughly the last two months, so do not rely on it to search for foundational papers in the field.  

## Referneces

- [Semantic Scholar](https://www.semanticscholar.org)
- [Academic Graph API overview](https://www.semanticscholar.org/product/api)
- [Official API tutorial](https://www.semanticscholar.org/product/api/tutorial)
- [Academic Graph API](https://api.semanticscholar.org/api-docs/graph)
- [Recommendations API](https://api.semanticscholar.org/api-docs/recommendations)
- Kinney R, et al. (2023). The Semantic Scholar Open Data Platform. arXiv:2301.10140. [https://arxiv.org/abs/2301.10140](https://arxiv.org/abs/2301.10140)
- Sellergren AB, et al. (2022). Simplified Transfer Learning for Chest Radiography Models Using Less Data. Radiology. [https://doi.org/10.1148/radiol.212482](https://doi.org/10.1148/radiol.212482)

## Session Info
```r
Sys.Date()
sessionInfo()
```

```
> Sys.Date()
[1] "2026-12-11"
> sessionInfo()
R version 4.5.3 (2026-03-11)
Platform: aarch64-apple-darwin20
Running under: macOS Tahoe 26.6.2

Matrix products: default
BLAS:   /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib 
LAPACK: /Library/Frameworks/R.framework/Versions/4.5-arm64/Resources/lib/libRlapack.dylib;  LAPACK version 3.12.1

locale:
[1] en_US.UTF-8/en_US.UTF-8/en_US.UTF-8/C/en_US.UTF-8/en_US.UTF-8

time zone: America/New_York
tzcode source: internal

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] ggplot2_4.0.4  dplyr_1.2.1    jsonlite_2.0.0 httr_1.4.9    

loaded via a namespace (and not attached):
 [1] vctrs_0.7.3        cli_3.6.6          knitr_1.52         rlang_1.3.0        xfun_0.62         
 [6] otel_0.3.0         generics_0.1.4     S7_0.2.2           labeling_0.4.3     glue_1.8.1        
[11] htmltools_0.5.9    scales_1.4.0       rmarkdown_2.32     grid_4.5.3         evaluate_1.0.5    
[16] tibble_3.3.1       fastmap_1.2.0      yaml_2.3.12        lifecycle_1.0.5    compiler_4.5.3    
[21] RColorBrewer_1.1-3 pkgconfig_2.0.3    rstudioapi_0.19.0  farver_2.1.2       digest_0.6.39     
[26] R6_2.6.1           tidyselect_1.2.1   curl_8.1.0         pillar_1.11.1      magrittr_2.0.5    
[31] withr_3.0.3        tools_4.5.3        gtable_0.3.6      
```