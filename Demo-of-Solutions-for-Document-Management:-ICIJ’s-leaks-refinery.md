_Part of "Demos: Solutions for Document Management" (10 minute presentations of existing document platforms). Presented by Mar Cabra and Matthew Cuarua._

--

+Network of Investigative Journalists, network of trust, +190 journalists in more than 65 countries.
50% of the team is in data + research unit. Tools to help journalists.

Some examples of ICIJ's work:
Secrecy for sale: 260 GB, 100.000 COMP.
Swiss leaks: 100k HSBC clients $100 billion

Work with journalists from the beginning: our key is that we work together with news organizations. They are not publishing partners, we work together for 6 to 8 months. 

For unstructured data:
raw files (data + metadata)
     detect the type (file, attachment)
          do we know how to extract the text?
               if we don’t know, log and tackle later	
                    if we do, extract, OCR repeat

3 million x 3 seconds per file = 1 year, running in a single machine.
Managed to work on this: 1 year / 35 machines —> 11 days! YOHOO

**To navigate the data: project called Blacklight **(Ruby on rails), Open Source although we haven’t released all the features yet. Will also open source the changes. It has 200+ users in this project showed in the presentation. Some of them are not IJ and some of them are not from ICIJ.

Lucene syntax queries with proximity matching!
Limit results / data update, path, year created or sent, type

Something important for us is journalists to share what they find: platform for making the journalists post their investigations, share links, files, be updated on what happens
**Social networking / kind of a Facebook for IJ **(name?)
It’s where most of discussions about development occur.

**Linkurious for graph analysis. **Neo4j. Something important that has for journalists is that it let’s you do a fast analysis and “My notes”. Here’s where structured data comes together.

**Unstructured data extraction**
ICIJ Extract, open source, Java: https://github.com/ICIJ/extract), leverages Apache Tika +. Much more advances than the Tika and bundles other libraries.

### The next steps:
* Entity extraction
* Making our data silos talk (Big issue).

### Our current challenge (global data sharing):

Trying to allow a platform that would connect different investigations + using the data they’ve already collected.

**Offshore laks <-> Bank accounts**
* UK Contractors
* Sanctions data / USA (One-way data check)
* Argentinians fraudsters
* Indian politicians

*Basic simple tool that can allow to index our data. 

What we know is that they prefer to work in a close area, because of the nature of the information. Maybe later we’ll work on giving more access to others.
