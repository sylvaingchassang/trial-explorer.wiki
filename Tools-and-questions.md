This project has two objectives:
1. build tools to better explore the ClinicalTrials.gov database;
2. use these tools to answer questions of substantial interest.

We will go back and forth between these two objectives.

#### Examples of tool use-cases
- Assemble all trials 
    1. on a given disease
    1. testing a given drug
    1. started before/after, closed before/after a certain date
    1. sponsored by a pharma company/by a public research institute
 
- Given a trial, extract
    1. the drug it tests
    1. the disease it studies
    1. related drugs, studies
    1. related trials before, related trials after
    1. start and completion date
    1. funding type
    1. pre-trial outcomes, post-trial outcomes per trial
    1. patient covariates

#### Examples of questions
1. Which diseases are being researched? How do they compare to the diseases that kill people? Who funds research on what diseases?
1. What research is being done on antibiotics? Who funds it? What is the likelihood that a new drug will be available in 5 years?
1. What research is being done on orphan diseases? Who funds it? How does the pattern change over time?
1. What is the distribution of treatment effects? For different types of trials? Has it changed over time? Are sample size choices efficient? Who does me-too research?
1. How well balanced are trial designs? Could this be improved?
1. Who funds what in medical research?
1. Does previous trial data predict future trial data? What experiments are most informative? Who funds the most informative experiments? 
1. How well can we predict trial outcomes for past data? What process best describes the production function of drugs? Can we predict the probability that there is progress on different diseases in the next few years?
1. Which trials are predictable given past data? Which trials are unpredictable? Who runs what?
1. Which trial results are most reliable, i.e. predict future trial results for the same drug? Who runs them?
1. How do trials funded by pharma vs public research differ?
1. What is the predictability of treatment effects from phase II to phase III? 
1. How do treatment effects vary across patient populations? How should this inform regulatory policy?
1. What proportion of studies concerns new compounds?  
1. What drives R&D efforts?
1. How does trial data predict market success? FDA approval?
1. Can we detect p-hacking? How does it vary by disease, funding source, research entity?
