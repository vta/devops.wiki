[TOC levels=1-4]: # "#### Table of Contents"

#### Table of Contents
- [Developer Guidelines](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#developer-guidelines)
    - [Agile development standards](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#agile-development-standards)
    - [Software development tools](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#software-development-tools)
        - [JetBrains IntelliJ Ultimate](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#jetbrains-intellij-ultimate)
            - [IntelliJ Plugins](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#intellij-plugins)
        - [Microsoft Visual Studio](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#microsoft-visual-studio)
    - [Database design tools](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#database-design-tools)
        - [MySQL Workbench Community Edition](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#mysql-workbench-community-edition)
        - [pgModeler](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#pgmodeler)
    - [Project Management](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#project-management)
    - [Version control and change management](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#version-control-and-change-management)
    - [Security recommendations](file:///home/linuxwebexpert/SCVTA/CLOUD/devops-draft.wiki/Development/Developers.md#security-recommendations)

# Developer Guidelines
The VTA has a Board of Director's initiative to become an innovator in technology within Silicon Valley for other government agencies to learn and adopt software development best practices, industry-standards, technical knowledge, and further promote public transit adoption.

As such, we have decided upon a limited set of industry-standard tools for everyday development tasks that promote best practices and adherence to acceptable coding/security policies.

We recommend reading our Agile Development Guidelines first to get an overview of VTA developer, vendor, and partner expectations and best practices for team collaboration.

<a href="./assets/originals/VTA_Agile_Development_Guidelines.odp" title="VTA Agile Development Guidelines">
<img src="./assets/images/VTA_Agile_Development_Guidelines_page-1.png" title="VTA Agile Development Guidelines" />
<br/>
Please review the VTA Agile Development Guidelines
</a>

## Agile development standards
We have identified the standards as set forth by GitHub and the Agile Alliance to be acceptable coding practices for application development and production deployment.  We recommend developers adhere to the guidelines, templates, process flows, and terminology defining Agile methodologies and feature branch workflows with team collaboration.

 - [Agile Essentials](https://www.agilealliance.org/agile-essentials/) - Agile methodologies source reference
 - [Agile Glossary](https://www.agilealliance.org/agile101/agile-glossary/) - Agile terminology definitions and usage contexts
 - [GitHub Best Practices](https://resources.github.com/videos/github-best-practices/) - GitHub recommendations
 - [GitHub Hello World](https://guides.github.com/activities/hello-world/) - GitHub feature branch team workflow example
 - [YouTube GitHub Video](https://www.youtube.com/watch?v=oFYyTZwMyAg) - GitHub pull requests, branches, and merging

## Software development tools
An enhanced text editor such as Sublime or Notepad++ does not provide sufficient code hinting, syntax checking, class inspections, and an actual IDE (Integrated Development Environment) for running unit tests and step/trace debugging. **Please do not use a text editor**.

We recommend using a real IDE (Integrated Development Environment) and favor the JetBrains products where ever possible in development as their feature sets tend to be the richest, most mature, and widely supported for all languages and platforms.  Using specific Microsoft Visual Studio tools is undoubtedly appropriate when working with Windows-specific applications, servers, databases, and back-office applications.

### JetBrains IntelliJ Ultimate
Easily the most advanced, complete, full feature set, most productive editor tools, and robust IDE available for quality code development and maintenance today. The vast selection of marketplace plugins, integrations, and command-line interface tools makes this IDE our top choice for design, development, and deployment.

 - [IntelliJ Ultimate Edition](https://www.jetbrains.com/idea/features/)
 - [IntelliJ Forum Support](https://intellij-support.jetbrains.com/hc/en-us/community/topics)
 - [IntelliJ Documentation](https://www.jetbrains.com/help/idea/installation-guide.html)

#### IntelliJ Plugins
Download the JetBrains Toolbox and then install the Trial Edition of IntelliJ  Ultimate.  Once installed, talk with lead for license key activation. After you have  successfully installed IntelliJ Ultimate please install the following plugins:

 - [.ignore](https://plugins.jetbrains.com/plugin/7495--ignore/) - .gitignore file management extension
 - [BashSupport](https://plugins.jetbrains.com/plugin/4230-bashsupport/) - Bash shell script programming extension
 - [CSV Plugin](https://plugins.jetbrains.com/plugin/10037-csv-plugin/) - CSV file handling and data transformation plugin
 - [Docker](https://plugins.jetbrains.com/plugin/7724-docker/) - Docker container support
 - [Git Flow Integration](https://plugins.jetbrains.com/plugin/7315-git-flow-integration/) - Git Flow integration including Changelogs and Release Notes
 - [GitToolbox](https://plugins.jetbrains.com/plugin/7499-gittoolbox/) - Git Toolbox with advanced GUI based tools for version control
 - [Karma](https://plugins.jetbrains.com/plugin/7287-karma/) - Javascript testinig framework integration extension
 - [Markdown Navigator](https://plugins.jetbrains.com/plugin/7896-markdown-navigator/) - Intelligent GFM Markdown support, syntax checking and live previews
 - [Table Of Contents Extension](https://github.com/vsch/idea-multimarkdown/wiki/Table-of-Contents-Extension) - Markdown Navigator automatic table of contents feature
 - [Perl](https://plugins.jetbrains.com/plugin/7796-perl/) - Perl programming language IDE extension for IntelliJ
 - [PhoneGap/Cordova Plugin](https://plugins.jetbrains.com/plugin/7436-phonegap-cordova/) - Cordova framework support with project wizard and event handling
 - [PHP](https://plugins.jetbrains.com/plugin/6610-php/) - PHP programming language IDE extension for IntelliJ
 - [PHP Annotations](https://plugins.jetbrains.com/plugin/7320-php-annotations/) - PHP Annotations support with class inspections and validation tools
 - [PHP Inspections (EA Extended)](https://plugins.jetbrains.com/plugin/7622-php-inspections-ea-extended-/) - PHP Inspections for static code analysis and conformance
 - [Python](https://plugins.jetbrains.com/plugin/631-python/) - Python programming language IDE extension for IntelliJ
 - [Symfony Support](https://plugins.jetbrains.com/plugin/7219-symfony-support/) - Symfony 4 micro-kernel framework support for IntelliJ
 - [Twig Support](https://plugins.jetbrains.com/plugin/7303-twig-support/) - Twig templating language support with type hinting, inspections, and path referencing

 _Simply open File -> Settings -> Plugins: then browse Marketplace and install the above and restart IDE_

### Microsoft Visual Studio
When project requirements need to read/write access to Microsoft services like SharePoint, MSSQL, O365, and .NET services, it is recommended to use their Visual Studio IDE tools to provide code testing and coverage appropriately.  As it provides Microsoft proprietary insights to proper usage of their operating system specific platform services.

 - [Wikipedia - Microsoft Visual Studio](https://en.wikipedia.org/wiki/Microsoft_Visual_Studio)
 - [Visual Studio Documentation](https://docs.microsoft.com/en-us/visualstudio/?view=vs-2019)
 - [Visual Studio Testing Tools](https://visualstudio.microsoft.com/vs/features/testing-tools/)
 - [Visual Studio GitHub Extension](https://visualstudio.github.com/)

## Database design tools
Many VTA projects require a relational database to correlate information from different sources and provide the data transaction history for reviewing application events.  Occasionally business logic and application design requirements need a key/pair or NoSQL database implementation to provide analysis of data trends, out wires, anomalies, and identify patterns using machine learning or business intelligence tools.

We request developers to use database IDE tools to provide documentation with application proposals, designs, and revisions, including an ERD (Entity Relationship Diagram) to assist in visualizing the schema dependencies and intended application business logic.

### MySQL Workbench Community Edition
We have found the MySQL Workbench tool to be an excellent resource similar to IntelliJ as it provides a rich RDBMS (Relational Database Management System) IDE for designing database Schemas with foreign key relationships between the tables.  The toolset found MySQL Workbench is dynamic enough to be applied to other RDBMS systems supporting CSV file import/export methods to provide documentation,  schema diagrams, and maintain version control for production systems.

- [MySQL Workbench Community Edition](https://dev.mysql.com/downloads/workbench/) - Download link for Open Source Community Edition
- [MySQl Workbench Manual](https://dev.mysql.com/doc/workbench/en/) - Documentation for MySQL Workbench with tutorials
- [MySQL Workbench Plugins](https://mysqlworkbench.org/category/plugins/) - Collection of plugins and documentation
- [MySQL Workbench Data Dictionary](https://github.com/linuxwebexpert/workbench-data-dictionary) - Generates documentation from model schema

### pgModeler
VTA also makes extensive use of PostgreSQL databases specifically focused on PostGIS operations with GPS data and GIS analysis tools for public transit planning and traffic congestion management purposes.  For this reason, we recommend using the following available PostgreSQL IDE open-source tools freely available on the web today.

- [pgModeler](https://pgmodeler.io/support/installation)
- [pgModeler Documentation](https://pgmodeler.io/support/docs)

## Project Management
In keeping with Agile methodologies best practices for software development, the VTA development team, and software development vendors or partners are expected to correlate their GitHub activities with either our [OpenProject ](https://projects.vta.org/) instance or similar tools like Asana for project management.

We have adopted the practice of referencing GitHub issues with OpenProject work package items and vice versa.  This practice of associating the project activity with the development activity has significantly improved our coding standards and daily development workflow.

> The easiest method to implement the documentation linkage is by hyperlinking the GitHub issue back to the OpenProject or Asana URL as the **_very first line of the issue_ using PIPE POUND URL notation**:
```|# - https://projects.vta.org/projects/devops-server/work_packages/66/activity```

Conclusively this indicates which feature, epic, task, or user story the GitHub issue is associated with and helps identify the progress of the Sprint and total completion of the feature branch or milestone.  Conformance to the PIPE POUND URL notation is strongly encouraged as it permits automated Sprint and Project Management integration of workflows, timelines, and developer activities.

## Version control and change management
VTA adheres to the current industry recommended Agile and SDLC ([Software Development Life Cycle](https://en.wikipedia.org/wiki/Systems_development_life_cycle)) best practices for software versioning and production deployment procedures.

Developers, both internal and external, are expected to follow the [Git Feature Branch model](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) as it provides automated project management workflows using [GitHub issue tickets](https://help.github.com/en/articles/creating-an-issue) and [project boards](https://help.github.com/en/articles/about-project-boards).

Change management and production deployments are managed and validated with traditional UAT (User Acceptance Testing) sign-off of work completed as [done/done](https://www.agilealliance.org/glossary/definition-of-done).

Upon testing validation, all production releases receive a [Semantic Versioning](https://semver.org/) tagged release number along with updated changelog notes.  Only tagged and documented releases are acceptable for production usage and deployment.

## Security recommendations
VTA follows the principles and practices recommended by [Open Web Application Security Project (OWASP)](https://www.owasp.org/index.php/Main_Page) specifications for application development and deployment. All software applications should conform to the [Core Rule Set](https://coreruleset.org/) used by [ModSecurity](https://modsecurity.org/) for Apache and Nginx servers.

Application development workflows should include [static code analysis](https://www.owasp.org/index.php/Static_Code_Analysis) and [application security principles](https://www.owasp.org/index.php/Category:Principle) to identify any possible web security risks, including XSS, CSRF, CORS, SQL Injection, and privacy risks associated with the exchange of information.

 - [OWASP Top 10 - 2017](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf) - The Ten Most Critical Web Application Security Risks
 - [The Core Rule Set](https://www.owasp.org/images/d/dd/The_Core_Rule_Set.pdf) - Generic detection of application layer attacks
