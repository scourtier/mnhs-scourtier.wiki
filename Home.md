# Motivation: Ontologies
An ontology is a formal description of a knowledge domain, similar in spirit to a data dictionary but, with the approach I advocate, more rigorous. For example:

* an Employee has a Name;
* an Employee has a Role;
* a Supervisors is an Employee;
* a Supervisor-Assignment designates a Supervisor;
* a Supervisor-Assignment designates an Employee;
* etc.

All data collection initiatives are necessarily preceded (knowingly or not) by ontological commitments which are made independently of any particular data storage/retrieval mechanism.
In fact, when one is "designing a spreadsheet," one is really designing an ontology and merely implementing it in, say, Excel or Google Sheets.
The ontology could just as well be implemented in an SQL database, a NoSQL database (e.g. MongoDB, Google Datastore), a graph database (e.g. Neo4J, OrientDB), CSV files stored in a file-system, or even in tables on sheets of paper.

For example, consider a risk-management spreadsheet with headings 'Description,' 'Severity,' 'Likelihood, 'Priority.' The implicit ontology is:

* a Risk has a Description;
* a Risk has a Severity;
* a Risk has a Likelihood;
* a Risk has a Priority;

Once data have been collected in the context of an ontology, the data and the ontology are tightly coupled.
Suppose in the example ontology above that half-way into data collection it is recognized that any assignment of priority must be specious if 'Est. Cost of Resolution' isn't taken into account. 
Then, although appending an additional column heading may be a simple matter, back-populating its values will probably not be, and analysis of the existing data will fail to supply any valid insights until amended.

Suppose, even more catastrophically, that the need to tie risk issues to zones at various sites is recognized.
In this case, there may be a single risk present in several zones, yet there may also be a single zone having many risks (a many-to-many relationship).
Now, the previous difficulties will apply, plus the entire collection scheme will need to be restructured into at least three different tables with cross references (not a pleasant structure to work with in Excel et al.), and major surgery will need to be carried out on the existing data set (if it's even worth the intern hours).

Some important observations re the preceding:
* The fates of data collection initiatives are sealed in the conceptual realm, well before any software has been involved.
* If data are to be stored, processed, aggregated, filtered, searched, and analyzed, then their corresponding ontologies must be logically consistent (in an absolute, mathematical sense) to prevent the all-too-common situation (oft lamented by statisticians) wherein, having completed collection, it is discovered that the data can't possibly answer the research question.
* Domain knowledge is required from the outset, but must be expressed formally. I.e. a lot of careful thinking has to be carried out by both technical and non-technical personnel.
* Ontologies themselves can change for legitimate reasons (after all, they're just higher-order forms of data), and therefore need to be tracked.
* Adopting an off-the-shelf data solution (e.g. the energy tracking software examined a few years ago) necessarily entails commitment to an ontology which may not map to the actual problem at hand, a situation that will be difficult to anticipate unless an ontology is constructed in advance of software selection.
* It is extremely common to be faced with relatively simple situations that (with mathematical certainty) can't be modeled with a single spreadsheet containing rows of observations.
* Using ad hoc approaches to get around this results in data that isn't uniform enough to be queried reliably.
* Idiosyncratic, undocumented ontologies and data stores make hand-offs dicey and can result in substantial amounts of data being rendered useless when the person who understands it leaves.

In summary, data projects require a lot of Careful Thinking that Software Can't Do for You, and this thinking must be done on a per-project basis. So no matter what the long-term CRM strategy is, the above concerns will need to be addressed somehow. In my experience, those concerns wind up being the most substantial part of the effort.

Luckily, [databases are categories](http://math.mit.edu/~dspivak/informatics/talks/galois.pdf), a mathematical object which has a very intuitive "user interface," so to speak. So intuitive that I think we could use them as mathematical data dictionaries without anyone having any idea they're doing math. Then those data dictionaries could literally generate working databases (which I'll demonstrate), and make ontological evolution smoother. 

A push toward this style of addressing web data has been going on for long time (see [the semantic web](https://en.wikipedia.org/wiki/Semantic_Web)) but has been built on a messier form of "data dictionary." It's worth looking into though, since the fundamental problem it's trying to solve concerns "small data" with complex structure (which I maintain is at the heart of MNHS's data issues) rather than "big data" with simple structure, (which I maintain inhabits a different universe than the MNHS altogether).

This is getting long, so here is...

# a pot-pourri of related ideas that we probably won't have time to cover in the first meeting:

- my understanding was that the initial aim of the sustainability manager was to create a system/protocol that could be maintained without a dedicated staff member
  - my research has been directed at that problem
  - I feel that there are systemic IT improvements that are prerequisite
- no one reads paper reports
- online reports can have cool-looking visualizations/interactions
- tracking reports is a PITA
- reports can be generated from data and published to the web dynamically
  - requires database (our highly structured input source) + server space
- living documents (wiki) + living data should be a goal
- new strategy requires different approach/tools (more programmer-oriented) e.g. GitHub + wiki
  + my argument is that using a New System for this is worth it since:
    - this stuff is par for the course in data science and software development
    - the Existing Systems are file hierarchies or dumps; every new file hierarchy is actually a brand new, largely undocumented New System, and so is every new spreadsheet and word document. We should be working toward, essentially, an internal MNHS version of Wikipedia (which could, perhaps, act as a staging area for a future external version), and a centralized repository for observational data.
- structure is the big deal
  + whether data from an old system can migrate to a new system is less a function of the specific technology stacks involved, and more a function of the logical structure of the data itself.
    - TODO In principle, all data at the MNHS
- the primary insight is that whether a data system for Sustainability is successful over the long term is determined firstly by the quality of the "schema," the mathematical (or relational if you prefer) model encoding the ontology of the problem statement---not the particular software system used to encode it.
  + Stated even more strongly: from the perspective of the average user, a "database" is just a (generally irritating) means of interacting with a conceptual model of the user's problem domain, a model which exists independently of any particular software system.
    + In fact, much confusion results from the conflation of the database system and its underlying conceptual model.
- MNHS likes to change its models, so a way to transition between models is required
- There exists a mathematical framework for crafting these models intelligently
- Going forward, the institution will need people with the skill set required to manage the (modest) infrastructure I intend to build. If expert decision makers routinely face scenarios where observational data is needed, but is not readily acquired due to having been lost, corrupted, dispersed, or ignored---or even from not having personnel with the expertise required to access it---then the value of their expert decision making is greatly reduced relative to the value of a non-expert with access.
- [reproducible research](https://en.wikipedia.org/wiki/Reproducibility#Reproducible_research)
  + A major problem with the use of software like Excel is that it facilitates the creation of un- (or at least poorly-) documented models and encourages users to make undocumented changes. If analysis is carried out using programming or query languages, then code can be audited if there is ever suspicion of error. It can also provide direction for new individuals taking up the work.
  + The value of analyses carried out by consultants is compromised if their methods aren't well documented and adaptable.
  + Reproducible research is a critical part of any transparency initiative.
- TODO point about revision control being useless unless contextualized
- TODO open source software is an obvious win for cultural institutions
- TODO insert an example of poor modeling choice necessarily leading to useless database

