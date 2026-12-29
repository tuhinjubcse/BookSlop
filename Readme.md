    Temporary Repo for Code and Data for Generative AI floods and dilutes the market for books.

    This is the repo for a working paper. We will release everything including scripts for reproducibility after formal peer review and paper acceptance.
    
    Due to the sensitive nature of the data which includes proprietary sales and copyrighted books we cannot share every detail on Github.
    Email tchakrabarty@cs.stonybrook.edu for more details if you have genuine interest.

    The json file is a tiny aggregate snapshot of a very big sales data file (which was actually used for all analysis using R). It is provided to get an understanding of the data and not meant to replicate the paper findings. 
    
    For all analysis we use the first 90 days revenue (launch window).
    The "total revenue" is sum of daily price * units sold. For missing sales entry we take the median and fill the row. 
