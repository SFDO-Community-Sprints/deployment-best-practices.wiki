# Chicago Sprint (Oct 30-31, 2023)

## Project Team & Accomplishments
Diverse, rich, dynamic consultation about common practices, challenges, and opportunities for deploying solutions on the Salesforce platform. Built a foundation for a bridge to future practices.  Started a dialogue about what it looks like for our orgs and communities to move forward - beginning with what we know, and envisioning what might be.  We realize that there are so many personas and circumstances involved, and spent time identifying and defining opportunities, challenges, and circumstances for each, so we can help define what would be helpful for the community. 

## Contributors
Judi Sohn, Jason Lantz, Michael Kolodner, Heath Parks, Jessica Rosenberg, Leigh Petersen, Daniel Gorton, Sita Kunz Samuel Kennet Rajkumar, Greg Brice, Ethan Norris, Cassie Supilowski, Tim Calalang, Akash Mishra, Taylor Moyer, Mary Pustejovsky, Kim Schaefges, David Reed, Arthur Price, David Cheng, Katy Porray

## Future Contributions


## Notes from Day 1
### Ways to frame the conversation
1. Lifecycle of a project
* Implementation phase
* Ongoing maintenance/enhancement
* Change management
* Continuous improvement, adaptability, responding to change
* Requirements > Build > Deployment
* What to build, where to build it, how to build it, how to move it
* What, how to build - out of scope for today
* Assume ‘Definition of Ready’ is met - focus on how do we deliver it
2. Lifecycle of a team
* Devs, admins, size
* Solo admins/small teams
* In-house teams - what applies, what is relevant? 
* SI partners - how to help clients get set up with best practices?
* New skillsets, new terminology, new concepts
* Do teams have a dedicated ‘deployment specialist’ or is this another hat worn by an admin or another team member? 
3. Different organizations
* Every org, every team is different
* Some orgs do not have a sandbox :( 
4. Commonality: Everyone has a production org.  Changes flow into this org.  How can this change stream be managed?  What practices can we align around? Those practices may differ/change. 
* What are guardrails, when/how do we move outside those guardrails (safely)?  How to know what to apply, when? 
>>
### [Salesforce Well-Architected](https://architect.salesforce.com/well-architected/overview)
* Trusted (Secure, Compliant, Reliable)
* Easy (Intentional, Automated, Engaging)
* Adaptable (Resilient, Composable, Application Lifecycle Management (ALM))
* Now what? How do we make recommendations more accessible to this ecosystem?
>>
### Ideas
1. Create straightforward, ‘start-here’ guide for someone starting on this journey
* Build a matrix to guide decisions?  Similar to https://architect.salesforce.com/decision-guides/build-forms
2. Identify steps/best practices for:
* Pre-deployment
* Deployment
* Post-deployment
3. Trailhead ‘Haunted House’ - instead of step-by-step guide, something that went wrong, how to find & fix it
>>
### Challenges
1. Sandboxes
* Refreshes
* Documentation - types of orgs, uses, etc
* Sandboxes can be old, out of sync, have who-knows-what in it… 
* Effort to configure sandboxes, prep data, setup integrations, etc. may make refreshing sandboxes difficult/lengthy process
* Not all orgs have sandboxes to spare
2. Dev/Build
* Overwriting changes 
* Losing changes made by others
* Untangling changes
* Where does latest development reside?  
* What is source of truth?
3. Testing
* ‘Hi-fidelity with production’ - is there an environment that is enough like production, that we can test confidently there?
* Shifting left - 
* How much can you test to the left of sandboxes? 
* LDV in sandboxes
4. Release management
* Salesforce 3x/year
* Apps/packages/products 
* Internal releases
* Configuration as data
* Undeployable changes
* Deployment issues/errors
* Release vs deployment - every release is a deployment, but not every deployment is a release
* USERS! (in different environments)
* What can be done safely in Prod?  When/how to sync into sandboxes (i.e. reports)
5. Governance/advisory
6. Takes more time to follow best practices
* “The right tool” may not solve the problem - 
* Involves people, processes, other transformation
7. Scratch orgs
* Opportunities/benefits of scratch orgs:
* Ephemeral orgs (can spin up, will go away - not persistent)
* Every org can use 40+ for free
* Cheaper more plentiful than sandboxes
* Useful for testing, preparing to deliver to multiple customers, etc. 
* Can isolate work better - less risk of overwriting or losing work
* Enables simultaneous work streams that are independent of each other
* Each change can be captured in version control
* Version control enables compliance, governance, automated checks, automated testing, history, etc
* Setup Audit Trail does not capture everything
* Challenges with scratch orgs
* High barrier to entry - difficult to set up.  Level of enablement, tooling, preparation is high
* Must understand dependencies of what should be in environment
* Not a copy of production - need to configure/specify/set up packages, etc. 
* Requires data seeding 
* Takes work to automate setup processes, etc
* Time to run automation
* Operational challenges
* Work collaboratively
* Keeping orgs in sync while work is inflight
* Building components that depend on data
* Can mitigate this with scratch org pooling - pre-configuring orgs that are ready to use

### Terminology
* Solutions vs implementations
* Deployments
* “DevOps” - Means different things, confusing term.  How do we scale up, scale down?  Meet needs of teams of different sizes, stages
* Source-driven development - Is it viable for all?  What are gaps to adopt?  How to make it more approachable? 
* Org-driven development - Is being done, widely, today
* “Source of truth”
* “Easy” - relative to different sectors/teams/persona.  What is ‘easy for developers’ may not be what is ‘easy for admins’ or what is ‘easy for a solo admin at a small org’
* ‘Shifting left’
* Composability - Learning how to build smaller, modular solutions that may be combined, and are reusable across organizations.  Especially useful for SIs, ISVs

### Starting assumptions for this week:
* Green-field (brand-new) implementation project
* Built on top of PMM 
* Planning to use source-driven development
* Focus on declarative, admin-friendly solutions

_I’m starting a new Salesforce implementation project.  I have identified the first application feature set I want to build and know how I want to build it in an org. 
I want to build this project to be as much in-line with recommendations of Salesforce Well-Architected’s recommendations around [Adaptable](https://architect.salesforce.com/well-architected/adaptable/overview) → [Application Lifecycle Management](https://architect.salesforce.com/well-architected/adaptable/resilient#Application_Lifecycle_Management) and [Packageability](https://architect.salesforce.com/well-architected/adaptable/composable#Packageability) while ensuring that implementing , maintaining, and operating the process is affordable and accessible. 
What exists today and what needs to be created to make this possible?_

### Starting with a common nonprofit use case: 
* Custom object with 3 fields
* When a Contact is created, a record in a custom object is automatically created, a task is created and assigned, an email is sent... Flow?
* Only certain users should be allowed to do this action
* We should be able to report on… (Custom report type?)
* Some things tried/built in development may not be ultimately deployed

### Who are we doing this for?
Identify Jobs To Be Done, Key Challenges / Limitations for:
1. Solo admin
2. Small team - admins & super users
3. SI/Consultant (delivering changes to clients)

### What are ways that we might deliver this? What are the characteristics of each path?
Identify Reasons, Risks, steps for:
1. Making changes directly in Production
2. Sandbox(es) with change sets
3. Sandbox(es) with version control (such as DevOps Center, 3rd party tools)
4. Scratch orgs

### Resources
* Code Builder (free instance of VSCode in the cloud)
https://developer.salesforce.com/tools/vscode/en/codebuilder/about
https://trailhead.salesforce.com/content/learn/modules/code-builder-quick-look/get-to-know-code-builder
* Data Generation Toolkit:
https://github.com/SFDO-Community-Sprints/DataGenerationToolkit
‘All About Sandboxes:
https://sfdo-community-sprints.github.io/DataGenerationToolkit/DataGenGuide
* CumulusCI
https://cumulusci.readthedocs.io/en/stable/
* D2X
https://launchpad.muselab.com/

### DEMO TIME
Jason Lanz, 2GP unlocked package deployment


## Notes from Day 2
_“I reserve the right to get smarter with new information!” - Kevin Bromer_

Reviewed perspectives outlined from yesterday.  Decided to walk-through each processes - no judgment!! 






