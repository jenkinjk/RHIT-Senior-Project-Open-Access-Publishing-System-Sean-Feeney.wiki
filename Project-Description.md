## Problem Statement

The problem we are attempting to solve is that online scholarly journal publishers charge heavy fees for the use of their articles.  These fees inhibit the free flow of tacit knowledge, go only to the online journals themselves, not to supporting the papers’ authors.  These authors are in some cases actually required to pay a fee to have their paper included in the journal, since their goal is a wide distribution of their article.  In the spirit of freedom of information, some authors have begun hosting their papers for free on their own personal websites, also known as “green publishing”.  This solution, however, has the problem of increased work for the authors and decreased usability for readers.  Since authors post their papers on separate sites, readers must navigate to each author’s homepage individually instead of having all of the information gathered together in one place.  

Our solution is a free, open source, online publishing system (we need a name) that allows authors to easily submit articles to be peer reviewed, and allows readers to efficiently search through the sum collection of reviewed articles.  We would also like to include a social-media-inspired functionality: the ability for readers with accounts to upvote or downvote articles, maintain a list of their favorite articles, follow their favorite authors and see what articles they are involved in or endorse.  

[General Use Case Scenario Diagram](http://i61.tinypic.com/b7mjp0.jpg)

[Senior Project Diagram](http://i58.tinypic.com/dxnvvq.jpg)

##### Background Information
[https://web.archive.org/web/20130913053433/http:/www.internetevolution.com/author.asp?section_id=984&doc_id=193015](https://web.archive.org/web/20130913053433/http:/www.internetevolution.com/author.asp?section_id=984&doc_id=193015)

[https://scholarlyoa.files.wordpress.com/2015/01/criteria-2015.pdf](https://scholarlyoa.files.wordpress.com/2015/01/criteria-2015.pdf)

[http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1525322/](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1525322/)

[http://publicationethics.org/files/Principles%20of%20Transparency%20and%20Best%20Practice%20in%20Scholarly%20Publishing.pdf](http://publicationethics.org/files/Principles%20of%20Transparency%20and%20Best%20Practice%20in%20Scholarly%20Publishing.pdf)

## Project Plan

##### Sprints

We will be doing weekly sprints for this project.  We will determine the features for each sprint during our client meeting at the start of the sprint.  We will assure code quality by holding code reviews before the end of each sprint.  Since we will likely be split up and working on different features, each person will check code off with someone from a different feature.  We will be releasing a working version of the system after each sprint.  

##### Risk Management

In order to manage risks in our project, we (Andrew) plan to keep a log of all of the risks in our project, containing their level of risk, their level of impact, and the back-up plan (if necessary) to be used.  We (Andrew)  will discuss and update our risk log once a week in our weekly meeting.  We (Andrew) have also appointed Andrew Davidson to be our (pessimistic) Risk Manager as a buffer against unrealistic optimism. Tyler has been elected as Interim Junior Associate Vice President of Risk Management. Jonathan has been appointed by our Board of Directors as Senior Assistant Manager of Internal Operations. As Senior Assistant Manager of Internal Operations, Jonathan has made the motion to select Asher as his Chief Project Lead Value Chain Officer.  

##### Configuration Management Plan

We are set-up to use GitHub as our version control system. We will manage it through consistent revisions of code and documentation before submission. We will use the metrics already provided by GitHub to monitor each member’s workload.  An important piece of managing our GitHub will be a plan for what items we will place under this repository and how they will be organized. All unit testing packages, code packages, and documentation will be placed under our GitHub repository. Besides a potential hook for integrating peer reviews into the code commit process, we do not plan to have any hooks for source code.  However, in order to maintain the integrity of our master code base, we will have two separate branches for our repository: Development and Production.  Code must be submitted to the development branch and peer-reviewed before it can be pushed to production.


## Testing Strategy

In a general sense, we plan to use peer review as the backbone of our testing strategy. Before committing code, a minimum of one other group member must review and approve of the work. This goes beyond coding submissions, as it applies to work of any kind including, but not limited to, submissions of documentation, homework/milestones, and any other ancillary deliverables.

On top of this, we plan to use Selenium for unit testing functionality of our eventual web application. For graphical testing, we may also use programs like Sikuli. By using unit testing software like Selenium and Sikuli, we will make sure each contributor is “double checking” their own work with a fine comb to catch any bugs before passing it off to the team for further inspection. This should promote quality work in both our coding and documentation.




[Live Google Doc](https://docs.google.com/document/d/1WiDci8vw6og6OHGGAJnCIpE2djZqEO792otl1qlUNIU/edit?usp=sharing)


