
[[/img/icon/Eddy4R-Icon-Master_lt-Blue-R.png| "eddy4R icon"]]

Contents:
- [eddy4R Background](#eddy4r-background)
- [DevOps Approach](#devops-approach)
- [Eddy-covariance Calculations](#eddy-covariance-calculations)

# eddy4R Background

eddy4R is a family of open-source packages for EC raw data processing, analyses and modeling in the R Language for Statistical Computing (R Core Team, 2016). As described in Metzger et al.(2017), eddy4R is being developed by NEON scientists with wide input from the scientific community (e.g., De Roo et al., 2014; Kohnert et al., 2015; Lee et al., 2015; Metzger et al., 2012; Metzger et al., 2013; Metzger et al., 2016; Sachs et al., 2014; Salmon et al., 2015; Serafimovich et al., 2013; Starkenburg et al., 2016; Vaughan et al., 2015; Xu et al., 2017). eddy4R currently consists of two public packages eddy4R.base and eddy4R.qaqc, with several additional packages in preparation, including eddy4R.stor, eddy4R.turb, eddy4R.ucrt and eddy4R.erf. eddy4R.base and eddy4R.qaqc are published here in conjunction with NEON’s release of EC Level 1 data products, and are now available in the (eddy4R public repo)[https://github.com/NEONScience/eddy4R].

# DevOps Approach

The NEON DevOps approach was fully documented in [Metzger et al. (2017)]("https://www.geosci-model-dev.net/10/3189/2017/"), so I will quote the paper below to give a brief description:

> NEON’s DevOps framework consists of a periodic sequence (Figure 2) that incorporates these workflow steps. For this purpose we define NEON Science as personnel working directly on the NEON project, and the Science Community, regardless of whether they also work on the NEON project, as anyone producing or using data, algorithms, or research products related to the NEON data themes (Atmosphere; Biogeochemistry; Ecohydrology; Land Cover and Processes; Organisms, Populations, and Communities): The science community contributes algorithms and best practices (1). Implicitly or explicitly, this embodies the DevOps: Plan stage – the algorithms most valued by the community are being incorporated. Together with NEON Science (2), these algorithms are coded in the open-source R computational environment (DevOps: Create stage). DevOps: Verify (testing) and Package (packaging) are performed as the code is compiled into eddy4R packages via the GitHub distributed version control system (3). NEON Science releases an eddy4R version from GitHub, which automatically builds an eddy4R-Docker image on DockerHub as specified in a “Dockerfile” (4; DevOps: Release stage). The eddy4R-Docker image is immediately available for deployment by NEON CI (5; DevOps: Configure & Monitor stages), the Science Community (1) and NEON Science (2) alike. Here the DevOps: Configure (computational resource allocation) & Monitor stages occur. Monitoring of end-user experience is also performed in GitHub (3) via issue-tracking.

[[/img/Contributing to eddy4R/DevOps_1.png| "DevOps Cycle]]

How this DevOps cycle is realized in Github is described in the figure below.

[[/img/Contributing to eddy4R/DevOps_2.png| "DevOps Github Cycle"]]



# Eddy-covariance Calculations

[[/img/eddies.gif| "eddies"]]

A current challenge for EC tower networks in informing regional and continental scale processes is instrument and computational compatibility. The computations involved in EC processing are complex and developmentally dynamic, making code portability, extensibility, and documentation paramount.The suite of eddy4R packages are used to process eddy-covariance data, i.e. calculating the net surface atmosphere exchange (animated depiction below) by combingin turbulent exchange and storage exchange estimates. 

[[/img/eddy-covariance.gif| "eddy-covariance"]]