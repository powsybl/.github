# PowSyBl maintainers

The PowSyBl project is split in several repositories so we decided to dispatch the responsibility of the repositories between maintainers, either for the code review or to release the code. The contact information for our main repositories is listed below.



## Java release train

### powsybl-core [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-core.svg?sort=semver)](https://github.com/powsybl/powsybl-core/releases/)
This [repository](https://github.com/powsybl/powsybl-core) provides the core features of the PowSyBl framework, such as the grid modeling, the support of several data exchange formats (CGMES, UCTE...), computation APIs (load flow, security analysis, sensitivity analysis, dynamic simulation...), time series.

**Reviewers:** all great contributors are relevant as reviewers. This repository has many very different features, do not hesitate to [ask the community for guidance](https://app.slack.com/client/TG8ALA0TB/CGAAPNWTY) before starting a development or when looking for a reviewer.  
**Committers:** [flo-dup](https://github.com/flo-dup), [geofjamg](https://github.com/geofjamg), [olperr1](https://github.com/olperr1), [zamarrenolm](https://github.com/zamarrenolm), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix), [rolnico](https://github.com/rolnico), [colineplqt](https://github.com/colineplqt)

### powsybl-diagram [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-diagram.svg?sort=semver)](https://github.com/powsybl/powsybl-diagram/releases/)
This [repository](https://github.com/powsybl/powsybl-diagram) provides modules to generate single-line diagrams and network graph diagrams.

**Reviewers:** [flo-dup](https://github.com/flo-dup), [geofjamg](https://github.com/geofjamg), [So-Fras](https://github.com/So-Fras), [AAJELLAL](https://github.com/AAJELLAL), [antoinebhs](https://github.com/antoinebhs), [EstherDarkish](https://github.com/EstherDarkish), [klesaulnier](https://github.com/klesaulnier), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [etiennehomer](https://github.com/etiennehomer), [Hyralc](https://github.com/hyralc)  
**Committers:** [flo-dup](https://github.com/flo-dup), [geofjamg](https://github.com/geofjamg), [So-Fras](https://github.com/So-Fras), [rolnico](https://github.com/rolnico), [Hyralc](https://github.com/hyralc)  

### powsybl-network-analysis [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-network-analysis.svg?sort=semver)](https://github.com/powsybl/powsybl-network-analysis/releases/)
This [repository](https://github.com/powsybl/powsybl-network-analysis) provides an implementation of the LoadFlow API based on the [powsybl-math-native](https://github.com/powsybl/powsybl-math-native) project.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix), [vidaldid-rte](https://github.com/vidaldid-rte), [SylvestreSakti](https://github.com/SylvestreSakti), [bperr](https://github.com/bperr)  
**Committers:** [geofjamg](https://github.com/geofjamg), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix), [vidaldid-rte](https://github.com/vidaldid-rte), [SylvestreSakti](https://github.com/SylvestreSakti), [bperr](https://github.com/bperr)  

### powsybl-open-loadflow-gpu 
This [repository](https://github.com/powsybl/powsybl-open-loadflow-gpu) is a research project aimed at adding a GPU-based solver to OpenLoadFlow, complementing the existing CPU-based solver. The initial use cases are: accelerating security and sensitivity analysis through massive parallelization of contingencies, and enabling more efficient integration into AI/GPU training workflows.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix), [vidaldid-rte](https://github.com/vidaldid-rte), [SylvestreSakti](https://github.com/SylvestreSakti), [gautierbureau](https://github.com/gautierbureau), [rolnico](https://github.com/rolnico)  
**Committers:** [geofjamg](https://github.com/geofjamg), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix), [vidaldid-rte](https://github.com/vidaldid-rte), [SylvestreSakti](https://github.com/SylvestreSakti), [gautierbureau](https://github.com/gautierbureau), [rolnico](https://github.com/rolnico)  

### powsybl-dynawo [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-dynawo.svg?sort=semver)](https://github.com/powsybl/powsybl-dynawo/releases/)
This [repository](https://github.com/powsybl/powsybl-dynawo) provides an implementation of the dynamic simulation API for the [Dyna&omega;o](https://dynawo.github.io/) time domain simulation tool.

**Reviewers:** [flo-dup](https://github.com/flo-dup), [gautierbureau](https://github.com/gautierbureau), [Lisrte](https://github.com/Lisrte)      
**Committers:** [flo-dup](https://github.com/flo-dup), [Lisrte](https://github.com/Lisrte), [alicecaron](https://github.com/alicecaron)

### powsybl-entsoe [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-entsoe.svg?sort=semver)](https://github.com/powsybl/powsybl-entsoe/releases/)
This [repository](https://github.com/powsybl/powsybl-entsoe) provides components specific to ENTSO-E-orientated processes.

**Reviewers:** [phiedw](https://github.com/phiedw), [colineplqt](https://github.com/colineplqt), [OpenSuze](https://github.com/OpenSuze)  
**Committers:** [phiedw](https://github.com/phiedw), [OpenSuze](https://github.com/OpenSuze)  

### powsybl-open-rao [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-open-rao.svg?sort=semver)](https://github.com/powsybl/powsybl-open-rao/releases/)
This [repository](https://github.com/powsybl/powsybl-open-rao) provides a modular engine for remedial actions optimization.

**Reviewers:** [bqth29](https://github.com/bqth29), [Godelaine](https://github.com/Godelaine), [pet-mit](https://github.com/pet-mit), [phiedw](https://github.com/phiedw), [RoxaneChen02](https://github.com/RoxaneChen02), [terriervik](https://github.com/terriervik)  
**Committers:** [bqth29](https://github.com/bqth29), [Godelaine](https://github.com/Godelaine), [pet-mit](https://github.com/pet-mit), [phiedw](https://github.com/phiedw), [RoxaneChen02](https://github.com/RoxaneChen02), [terriervik](https://github.com/terriervik)  

### powsybl-dependencies [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-dependencies.svg?sort=semver)](https://github.com/powsybl/powsybl-dependencies/releases/)
This [repository](https://github.com/powsybl/powsybl-dependencies) helps users with dependency management in PowSyBl.

**Reviewers:**  [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  
**Committers:** [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  

### powsybl-starter [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-starter.svg?sort=semver)](https://github.com/powsybl/powsybl-starter/releases/)
This [repository](https://github.com/powsybl/powsybl-starter) is a help for PowSyBl beginners: it makes the main PowSyBl functionalities available through one single dependency import.

**Reviewers:**  [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  
**Committers:** [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  

### powsybl-distribution [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-distribution.svg?sort=semver)](https://github.com/powsybl/powsybl-distribution/releases/)
This [repository](https://github.com/powsybl/powsybl-distribution) helps to generate a basic distribution of PowSyBl.

**Reviewers:**  [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  
**Committers:** [olperr1](https://github.com/olperr1), [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico)  



## Python libraries

### pypowsybl [![GitHub release](https://img.shields.io/github/release/powsybl/pypowsybl.svg?sort=semver)](https://github.com/powsybl/pypowsybl/releases/)

This [repository](https://github.com/powsybl/pypowsybl) provides a GraalVM integration of the PowSyBl libraries for Python developers.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [EtienneLt](https://github.com/EtienneLt), [colineplqt](https://github.com/colineplqt), [obrix](https://github.com/obrix), [bqth29](https://github.com/bqth29), [SGI-Landry](https://github.com/SGI-Landry)  
**Committers:** [geofjamg](https://github.com/geofjamg), [EtienneLt](https://github.com/EtienneLt), [obrix](https://github.com/obrix), [HugoKulesza](https://github.com/HugoKulesza), [Godelaine](https://github.com/Godelaine), [bqth29](https://github.com/bqth29), [SGI-Landry](https://github.com/SGI-Landry)

### pypowsybl-notebooks

This [repository](https://github.com/powsybl/pypowsybl-notebooks) provides some notebooks using pypowsybl for demos and tutorials.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [colineplqt](https://github.com/colineplqt), [obrix](https://github.com/obrix), [HugoKulesza](https://github.com/HugoKulesza)  
**Committers:** [geofjamg](https://github.com/geofjamg), [obrix](https://github.com/obrix), [alicecaron](https://github.com/alicecaron), [Godelaine](https://github.com/Godelaine), [HugoKulesza](https://github.com/HugoKulesza)

### pypowsybl-jupyter

This [repository](https://github.com/powsybl/pypowsybl-jupyter) contains widgets for pypowsybl in Jupyter notebooks.

**Committers:** [flo-dup](https://github.com/flo-dup), [rolnico](https://github.com/rolnico), [Hyralc](https://github.com/hyralc)

## Julia librairies

### powsybl.jl [![GitHub release](https://img.shields.io/github/v/release/powsybl/powsybl.jl.svg?sort=semver)](https://github.com/powsybl/powsybl.jl/releases/)

This [repository](https://github.com/powsybl/powsybl.jl) provides a GraalVM integration of the PowSyBl libraries for Julia developers.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [obrix](https://github.com/obrix)  
**Committers:** [geofjamg](https://github.com/geofjamg), [obrix](https://github.com/obrix)


## Community

### .github
This [repository](https://github.com/powsybl/.github) contains documents to explain how the PowSyBl organization works (code of conduct, maintainers, contributing, security). It also provides the templates for the issues and the pull requests. These documents are shared by all the repositories. The associated Github wiki contains the roadmap of the whole organization.

**Reviewers:** [So-Fras](https://github.com/So-Fras), [rolnico](https://github.com/rolnico), [olperr1](https://github.com/olperr1)  
**Committers:** [So-Fras](https://github.com/So-Fras), [rolnico](https://github.com/rolnico), [olperr1](https://github.com/olperr1)

### powsybl.github.io
This [repository](https://github.com/powsybl/powsybl.github.io) contains the source code of the PowSyBl organizational website.

**Reviewers:** [So-Fras](https://github.com/So-Fras), [colineplqt](https://github.com/colineplqt)      
**Committers:** all the committers

### powsybl-tutorials
This [repository](https://github.com/powsybl/powsybl-tutorials) contains the source code of the different [tutorials](https://powsybl.readthedocs.io/projects/powsybl-tutorials/en/latest/) presented on this website.

**Reviewers:** [So-Fras](https://github.com/So-Fras), [colineplqt](https://github.com/colineplqt), [rolnico](https://github.com/rolnico)   
**Committers:** all the committers



## Commons

### powsybl-parent [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-parent.svg?sort=semver)](https://github.com/powsybl/powsybl-parent/releases/)
This [repository](https://github.com/powsybl/powsybl-parent) provides the build configuration shared as maven pom files, shared by all our Java repositories.

**Reviewers:** [jonenst](https://github.com/jonenst), [Tristan-WorkGH](https://github.com/Tristan), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [achour94](https://github.com/achour94), [antoinebhs](https://github.com/antoinebhs), [AbdelHedhili](https://github.com/AbdelHedhili), [rolnico](https://github.com/rolnico), [olperr1](https://github.com/olperr1)  
**Committers:** [jonenst](https://github.com/jonenst), [rolnico](https://github.com/rolnico), [olperr1](https://github.com/olperr1)

### java-docker
This [repository](https://github.com/powsybl/java-docker) provides a base docker image with java and a 'powsybl' user to be used by our deployments.  
**Reviewers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [antoinebhs](https://github.com/antoinebhs), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs)  

### java-dynawo-docker
This [repository](https://github.com/powsybl/java-dynawo-docker) provides a base docker image that expands on java-docker by adding dynawo and its requirements.  
**Reviewers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [antoinebhs](https://github.com/antoinebhs), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs)  

### powsybl-dev-tools

This [repository](https://github.com/powsybl/powsybl-dev-tools) provides tools to help developers with debugging, such as a single-line diagram viewer.

**Committers:** [flo-dup](https://github.com/flo-dup), [So-Fras](https://github.com/So-Fras), [rolnico](https://github.com/rolnico)  

### powsybl-incubator

This [repository](https://github.com/powsybl/powsybl-incubator) provides incubating modules that are not mature enough to be released.

**Reviewers:** all the committers

### github-ci
This [repository](https://github.com/powsybl/github-ci) provides reusable workflows for running CIs and publishing releases, as well as shared GitHub Actions for the PowSyBl organization.

**Reviewers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [achour94](https://github.com/achour94), [rolnico](https://github.com/rolnico)   
**Committers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [rolnico](https://github.com/rolnico)  

### powsybl-benchmark [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-benchmark.svg?sort=semver)](https://github.com/powsybl/powsybl-benchmark/releases/)
This [repository](https://github.com/powsybl/powsybl-benchmark) provides various benchmarks for different PowSyBl modules, as
well as the result for the most common workflows (security analysis, loadflow, SerDe, etc.).

**Reviewers:** [geofjamg](https://github.com/geofjamg), [olperr1](https://github.com/olperr1), [rolnico](https://github.com/rolnico), [zamarrenolm](https://github.com/zamarrenolm), [NathanDissoubray](https://github.com/NathanDissoubray), [MatthieuSAUR](https://github.com/MatthieuSAUR)  
**Committers:** [geofjamg](https://github.com/geofjamg), [olperr1](https://github.com/olperr1), [rolnico](https://github.com/rolnico), [zamarrenolm](https://github.com/zamarrenolm), [NathanDissoubray](https://github.com/NathanDissoubray)


## Other Java libraries

### powsybl-network-store [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-network-store.svg?sort=semver)](https://github.com/powsybl/powsybl-network-store/releases/)
This repository provides a PostgreSQL implementation of the IIDM grid model.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [obrix](https://github.com/obrix), [rolnico](https://github.com/rolnico), [antoinebhs](https://github.com/antoinebhs), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)   
**Committers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [obrix](https://github.com/obrix), [antoinebhs](https://github.com/antoinebhs), [EtienneLt](https://github.com/EtienneLt), [SlimaneAmar](https://github.com/SlimaneAmar), [etiennehomer](https://github.com/etiennehomer), [jorismancini](https://github.com/TheMaskedTurtle)  


### powsybl-case-datasource [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-case-datasource.svg?sort=semver)](https://github.com/powsybl/powsybl-case-datasource/releases/)
This [repository](https://github.com/powsybl/powsybl-case-datasource) provides network case management.

**Reviewers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [antoinebhs](https://github.com/antoinebhs), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [jorismancini](https://github.com/TheMaskedTurtle), [antoinebhs](https://github.com/antoinebhs)

### powsybl-metrix [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-metrix.svg?sort=semver)](https://github.com/powsybl/powsybl-metrix/releases/)
This [repository](https://github.com/powsybl/powsybl-metrix) provides modules to run optimal power load flow on several network variants. Variants are generated through time series mapping on a base case.

**Reviewers:** [marifunf](https://github.com/marifunf), [rolnico](https://github.com/rolnico), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)  
**Committers:** [rolnico](https://github.com/rolnico), [marifunf](https://github.com/marifunf), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)  

### powsybl-afs [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-afs.svg?sort=semver)](https://github.com/powsybl/powsybl-afs/releases/)
This [repository](https://github.com/powsybl/powsybl-afs) provides a standardized way to organize the data for a power system study, called AFS (**A**pplication **F**ile **S**ystem). It supports some storage systems such as [MapDB](http://www.mapdb.org) or [Apache Cassandra](https://cassandra.apache.org). It is designed to be extensible using custom plugins to manage new types of data.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [rolnico](https://github.com/rolnico), [marifunf](https://github.com/marifunf), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)  
**Committers:** [rolnico](https://github.com/rolnico), [marifunf](https://github.com/marifunf), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)

### powsybl-hpc [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-hpc.svg?sort=semver)](https://github.com/powsybl/powsybl-hpc/releases/)
This [repository](https://github.com/powsybl/powsybl-hpc) provides two implementations of the Computation API, to distribute the computation using [MPI](https://www.open-mpi.org) or [Slurm Workload Manager](https://slurm.schedmd.com).

**Reviewers:** [rolnico](https://github.com/rolnico), [geofjamg](https://github.com/geofjamg), [MatthieuSAUR](https://github.com/MatthieuSAUR)       
**Committers:** [rolnico](https://github.com/rolnico), [geofjamg](https://github.com/geofjamg), [MatthieuSAUR](https://github.com/MatthieuSAUR)

### powsybl-optimizer [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-optimizer.svg?sort=semver)](https://github.com/powsybl/powsybl-optimizer/releases/)
This [repository](https://github.com/powsybl/powsybl-optimizer) provides an interface to use the Ampl optimizer.

**Reviewers:** [So-Fras](https://github.com/So-Fras), [olperr1](https://github.com/olperr1)   
**Committers:** [So-Fras](https://github.com/So-Fras), [olperr1](https://github.com/olperr1) 

### powsybl-eurostag

This [repository](https://github.com/powsybl/powsybl-eurostag) allows importing Eurostag format files.

**Reviewers:** [JB-H](https://github.com/JB-H)  
**Committers:** [geofjamg](https://github.com/geofjamg)  

### powsybl-open-loadflow-knitro-solver [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-open-loadflow-knitro-solver.svg?sort=semver)](https://github.com/powsybl/powsybl-open-loadflow-knitro-solver/releases/)
This [repository](https://github.com/powsybl/powsybl-open-loadflow-knitro-solver) is an extension to [PowSyBl network analysis](https://github.com/powsybl/powsybl-network-analysis)
allowing to solve the load flow equations with the non-linear solver Knitro instead of the default Newton-Raphson method.

**Reviewers:** [p-arvy](https://github.com/p-arvy), [Hadrien-Godard](https://github.com/Hadrien-Godard), [jeanneArchambault](https://github.com/jeanneArchambault), [amakhen](https://github.com/amakhen), [mdeboute](https://github.com/mdeboute), [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix)  
**Committers:** [jeandemanged](https://github.com/jeandemanged), [obrix](https://github.com/obrix)


## C++ libraries

### powsybl-iidm4cpp [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-iidm4cpp.svg?sort=semver)](https://github.com/powsybl/powsybl-iidm4cpp/releases/)
This [repository](https://github.com/powsybl/powsybl-iidm4cpp) provides a C++ implementation of the IIDM grid model.

**Reviewers:**  [gautierbureau](https://github.com/gautierbureau), [rolnico](https://github.com/rolnico)  
**Committers:** [gautierbureau](https://github.com/gautierbureau), [rolnico](https://github.com/rolnico)

### powsybl-math-native [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-math-native.svg?sort=semver)](https://github.com/powsybl/powsybl-math-native/releases/)
This [repository](https://github.com/powsybl/powsybl-math-native) provides a C++ implementation of sparse matrix, based on the [SuiteSparse](http://faculty.cse.tamu.edu/davis/suitesparse.html) project. This 64-bits library for Linux, Windows and MacOS is packaged as a Jar file and published on maven central.

**Reviewers:** [geofjamg](https://github.com/geofjamg)   
**Committers:** [geofjamg](https://github.com/geofjamg)

### powsybl-metrix [![GitHub release](https://img.shields.io/github/release/powsybl/powsybl-metrix.svg?sort=semver)](https://github.com/powsybl/powsybl-metrix/releases/)
This [repository](https://github.com/powsybl/powsybl-metrix) also provides a C++ implementation of optimal power load flow.

**Reviewers:** [marifunf](https://github.com/marifunf), [rolnico](https://github.com/rolnico), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)     
**Committers:** [rolnico](https://github.com/rolnico), [marifunf](https://github.com/marifunf), [klorel](https://github.com/klorel), [MatthieuSAUR](https://github.com/MatthieuSAUR)



## Microservices

### powsybl-case-server
This [repository](https://github.com/powsybl/powsybl-case-server) provides a web service for network cases management.
The [powsybl-case-datasource](https://github.com/powsybl/powsybl-case-datasource) repository is the client part of this service.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [SlimaneAmar](https://github.com/SlimaneAmar), [jorismancini](https://github.com/TheMaskedTurtle)      


### powsybl-network-store-server
This [repository](https://github.com/powsybl/powsybl-network-store-server) provides a persistent implementation of the IIDM grid model in [PostgreSQL](https://www.postgresql.org/) database. The grid model is exposed as a web service.
The [powsybl-network-store](https://github.com/powsybl/powsybl-network-store) repository is the client part of this service.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [EtienneLt](https://github.com/EtienneLt), [SlimaneAmar](https://github.com/SlimaneAmar), [jorismancini](https://github.com/TheMaskedTurtle), [etiennehomer](https://github.com/etiennehomer)    


### powsybl-network-conversion-server
This [repository](https://github.com/powsybl/powsybl-network-conversion-server) provides a web service that exposes conversion functions.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)    
**Committers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [SlimaneAmar](https://github.com/SlimaneAmar), [jorismancini](https://github.com/TheMaskedTurtle)    


### powsybl-single-line-diagram-server
This [repository](https://github.com/powsybl/powsybl-single-line-diagram-server) provides a web service to generate single-line diagrams.

**Reviewers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst),  [AAJELLAL](https://github.com/AAJELLAL), [antoinebhs](https://github.com/antoinebhs), [EstherDarkish](https://github.com/EstherDarkish), [klesaulnier](https://github.com/klesaulnier), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [etiennehomer](https://github.com/etiennehomer)    
**Committers:** [geofjamg](https://github.com/geofjamg), [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [EtienneLt](https://github.com/EtienneLt), [SlimaneAmar](https://github.com/SlimaneAmar), [jorismancini](https://github.com/TheMaskedTurtle), [etiennehomer](https://github.com/etiennehomer)    


### powsybl-network-viewer
This [repository](https://github.com/powsybl/powsybl-network-viewer) provides a service to display network-area diagrams, single-line diagrams and the substations, voltage levels and lines on a map.

**Reviewers:** [flo-dup](https://github.com/flo-dup), [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [rolnico](https://github.com/rolnico) , [AAJELLAL](https://github.com/AAJELLAL), [antoinebhs](https://github.com/antoinebhs), [EstherDarkish](https://github.com/EstherDarkish), [klesaulnier](https://github.com/klesaulnier), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [massimo-ferraro](https://github.com/massimo-ferraro), [Arnaud Marant](https://github.com/amarant), [Hyralc](https://github.com/hyralc)      
**Committers:** [flo-dup](https://github.com/flo-dup), [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [rolnico](https://github.com/rolnico), [SlimaneAmar](https://github.com/SlimaneAmar), [Arnaud Marant](https://github.com/amarant), [Hyralc](https://github.com/hyralc)

### powsybl-ws-commons
This [repository](https://github.com/powsybl/powsybl-ws-commons) provides commons for web services.

**Reviewers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)    
**Committers:** [jonenst](https://github.com/jonenst), [antoinebhs](https://github.com/antoinebhs), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [jorismancini](https://github.com/TheMaskedTurtle)  

### powsybl-ws-dependencies
This [repository](https://github.com/powsybl/powsybl-ws-dependencies) provides commons for web services.

**Reviewers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [AAJELLAL](https://github.com/AAJELLAL), [AbdelHedhili](https://github.com/AbdelHedhili), [achour94](https://github.com/achour94), [antoinebhs](https://github.com/antoinebhs), [ayolab](https://github.com/ayolab), [basseche](https://github.com/basseche), [celmhari](https://github.com/celmhari), [dbraquart](https://github.com/dbraquart), [EstherDarkish](https://github.com/EstherDarkish), [EtienneLt](https://github.com/EtienneLt), [FranckLecuyer](https://github.com/FranckLecuyer), [ghazwarhili](https://github.com/ghazwarhili), [klesaulnier](https://github.com/klesaulnier), [Mathieu-Deharbe](https://github.com/Mathieu), [Meklo](https://github.com/Meklo), [sBouzols](https://github.com/sBouzols), [SlimaneAmar](https://github.com/SlimaneAmar), [souissimai](https://github.com/souissimai), [thangqp](https://github.com/thangqp), [TheMaskedTurtle](https://github.com/TheMaskedTurtle), [Tristan-WorkGH](https://github.com/Tristan)  
**Committers:** [jonenst](https://github.com/jonenst), [etiennehomer](https://github.com/etiennehomer), [EtienneLt](https://github.com/EtienneLt), [jorismancini](https://github.com/TheMaskedTurtle), [antoinebhs](https://github.com/antoinebhs)


