London Conference Notes
FIRST DAY
9/40 What problem are we trying to solve? (Jonathan Stray)
What problems are we trying to solve? Why are there so many failed tools and so much overlap? The Who's Got Dirt model
Multiple ongoing platforms projects
Nothing interoperates (Ej: OC <-> Investigative Dashboard), protocol or even the concept
Duplication of expensive work (Overview: 655k, DocCloud: 2,629k, Investigative Dashboard 400k).
Basic collaborative workflows are slow / Who has the info-document you need is a manual process
Poorly understood analysis tasks + by dev, anyway. Regarding our experience, journalists don’t need big maps. We asked a lot of questions around what they do with the data. Open question to solve in this conference.
Poorly understood workflows. What formats does source data come in? Where is the data stored? How well does the OCR work? Metadata, files. 

Three types of solutions:
	Collaboration models - how (to get) people work (ing) together
	Interoperability APIs and formats - how the software works together
		*Requires API’s + standardization
	Workflow definitions 
	
Sustainability:
	Why are we writing code? What’s wrong with (every) commercial system?
	Grants are not a great long term funding model
	Business models
Thoughts:
*Drew: Technology is going to drive the form of journalism in the future, we have to talk with journalists, work together.
*Miguel: Turn this issue into a real thing.
*Drew: Semi structured interview. User research, spend a lot of time in usability testing. It has to be a long term commitment.
*Mar: A year and a half ago, ICIJ didn’t have a data “area”. Now half of the journalists work around it. We work directly with the users, we actually get user feature requests all the time. Let’s try to get them captive, and try to get them to be a captive audience. Develop while we have a captive audience.
*Drew: That’s actually a solution: have users.
*Smari: More focus on a more generalized, on purpose tools, that are meaningful, not that specific.
*Paul: Thinking a little bigger, building a tool with a general purpose, that could work for specific purposes.
*Mar: We work with investigative journalists and final users all the time, so we could work on keeping them captive.
*Chris: As a journalist your main interest is reporting. Why would I spend a day wondering why should I do something to make it more interesting to other people.
*Miguel: Journalists are the same type of user you’ll have in a startup: I don’t need you/why would I need you. You need to collaborate. What impact will this have in your work life. A strategy is working as a team with developers, that they are helping you.
Hub: we’ve been building hubs, where we ask people to be in there. 
*Paul: What Chris was describing is the old journalist. At OCCRP impact is really small, a reason for that is because we are a small group. The startup approach I think is what’s wrong, we should think about collaboration (There’s stories for everyone).
*Adam Hooper: Now we are talking about user research, OpenRefine is a widely used tool, but it hasn’t been updated for years. The tools that we use now are part of bigger programs (tradition?).
The business model I guess is to get something that’s done and getting it work better. But it works anyway.
*Drew: It’s difficult to convert our journalistic/reporting knowledge in a model. We can develop tools, try to get money, but that gets you away of the reporting.
*Jonathan: There’s a commercial version of Open Refine being developed.
*Blaine Cook: Open source is important if you want collaboration. I’m all for developing tools, but how do we do the Google Maps (instead of Open Street Map).
*Mar: Let’s also think about the content. Journalists don’t care the technology behind their work. Also, around sustainability, what could be useful would be micropayment model, that could enable journalists to do their work.
——-
Drew: How many Investigative journalists are out there? 2.000?
(Some people agree) 
*Eva: I think we have to be careful not to be developing for some niche investigative journalism. There are a lot of people working in investigative journalism, maybe not full time, but they are doing efforts. 
A lot of what you are doing is great, but it’s too much for investigative journalists. I’ve trained hundreds, and they can break Google Spreadsheet.
Drew: I think there are 2000 IJ that could use a tool. 100 dollars a month, if we get them all, it’s sustainable. These are not good numbers, maybe we should approach not full time IJ, but other communities, activists.
*Adam Hopper: Also, if you get all 2.000 with one tool, what tool would that be.
*Notes: Think about how startups work around Sales teams.

11/0 Demos: Solutions for Document Management

ICIJ / ICIJ’s leaks refinery
Mar Cabra, Matthew Cuarua
+Network of IJ, network of trust, +190 journalists in more than 65 countries. 50% of the team is in data + research unit. Tools to help journalists.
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
To navigate the data: project called Blacklight (Ruby on rails), Open Source although we haven’t released all the features yet. Will also open source the changes. It has 200+ users in this project showed in the presentation. Some of them are not IJ and some of them are not from ICIJ.
	Lucene syntax queries with proximity matching!
	Limit results / data update, path, year created or sent, type

Something important for us is journalists to share what they find: platform for making the journalists post their investigations, share links, files, be updated on what happens
Social networking / kind of a Facebook for IJ (name?)
It’s where most of discussions about development occur.
Linkurious for graph analysis. Neo4j. Something important that has for journalists is that it let’s you do a fast analysis and “My notes”. Here’s where structured data comes together.

Unstructured data extraction /
	ICIJ Extract, open source, Java: https://github.com/ICIJ/extract), leverages Apache Tika +. Much more advances than the Tika and bundles other libraries.

The next steps:
	Entity extraction
	Making our data silos talk (Big issue).

Our current challenge (global data sharing)
	Trying to allow a platform that would connect different investigations + using the data they’ve already collected.
	Offshore laks <-> Bank accounts
		UK Contractors
	+Sanctions data / USA (One-way data check)
	+Argentinians fraudsters
	+Indian politicians

*Basic simple tool that can allow to index our data. 
What we know is that they prefer to work in a close area, because of the nature of the information. Maybe later we’ll work on giving more access to others.

Investigative Dashboard (Smari McCarthy)
*About to be launched.
2.300 registered users, +-100 active / 550k docs, 2.5k research tickets
Python, Django; Postgress, ElasticSearch, Angular +

Challenges // 
Sitting on multiple terabytes of data
Structured and unstructured data
Tons of dif languages (17?) —> Hard to structure, OCR
We are trying to make things more general, so it can be adaptable for other needs
Over 30 collaborating, some of them not into sharing their data
Work environment

Tool:
Search / External Databases / Research requests / Files
Document search / Media search

Roadmap
Currently supports research tickets, file management, database lookup, meta search
Entity database (F. ex: Making pattern search is rather important) + editorial pipeline under development (F. ex: No system for sharing and editing documents)
Focus on internal needs

Thoughts:
It costed 4k. 

DocumentCloud
*Jonathan represented DocumentCloud.
Entirely grant funded: 2,6 million.
Users and docs: 1.4k organizations. You can share w/different people or with your organizations. 2.3 million docs, 29 million page. They are the largest users in active users.
Description: Many supported formats, Automatic OCR, Multiple languages, organize for project, easy to collaborate
Embeddable viewer: This is a good example about useful features for journalists, not necessarily IJ.
Collaborative analysis, editing.

Access / OS (main platform and various components available in Github —> https://github.com/documentcloud)
+Public documents
Experimenting with broadening their reach*, payments, other people outside the journalism area
Roadmap / Speed + stability; responsive, user analytics doc processing status, redesign user workspace, improve Embed
Sustainability / TB announced in the first quarter of 2016.

Tamedia Data Mining (Titus Platner + Didier Orel)
(http://www.tamedia.ch/en/) 
3k employees + 1 million revenue + media corporation in dif. regional, national media, including magazines
Offshore leaks w/ICIJ
Sth easy to input, that extracts the entities, “intelligently”
60 input languages (using ABBY Api) that gets translated to german, english and french
Find an advantage to work closely with journalists, because they are able to motivate them to share and also they can avoid bad data behavior
3 scenarios / (Missing)
Workflow / focus on acquisition of data. Very early stage. 
	Google > Abby > Systran > Expert ststem - Temis
		tesseract-ocr -> Translator ^

We are trying to develop a good feedback tool, not a tool, that inputs the data. About 30 formats.
The platform shows you:
Information filtered by: people, organization, data publishing date, phone numbers, currencies +
You can filter the results by clipboard, maps, hot topics +
Plus, set up alerts

Situation 1: automatization / works very well, but needs improvements
Situation 2: Entity extraction 
Situation 3: Live monitoring / Not so much for IJ, but pays the bills
Situation 4: Document storing, not collaborative (PAPER). Scanning, available for everyone in the organization.

They have a prototype running now, they are thinking about spending 1.5 million Euros.
For the time they have 20 users, plan in a year to have 150 users. They plan to eventually have 500 users.

Overview/docs (Adam Hooper)
https://www.overviewdocs.com/

200 users p/week 32million docs, in 5k doc sets
Built mostly by two developers over 3 years
Code: core is Scala (Play! framework); most plugins are NodeJS
Expenses: servers (700 - 800 month)
Income: grants, contracts for features

Problem: A lot of documents
Upload documents, folders to filter them. Search documents in folder. 
You can: View every document in the same platform, quickly.
You get: Word cloud / Multisearch + add them as a filter / Tree (Topic modelling) / Entities / Add view
Entities > Search for only these: take out english most common words
F.ex: Map all the company names.

Dif w/Document Cloud?
In DC you find documents, and then search them
In Overview, you can immediately see them and choose if the document works for you or not. It’s more for analysis.
They have 3 million documents, DC is a lot slower in doing these things.

Overview -> Like a file folder for anybody, w/any documents (PDF, Word, Excel, TVT, csv), on a deadline 
*support OCR.

Next: Faster display, multi user support, undo, timelines.

Examples
https://blog.overviewdocs.com/completed-stories/
https://github.com/overview/overview-server/wiki/news-stories
