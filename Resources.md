
## Learning Resources
At [https://www.linkedin.com/learning/](https://www.linkedin.com/learning/), you will find most of the WordPress learning resources you will need in the subject, and more. Make sure that you schedule your time each week to watch and practise.

- [Playlist of most/all recommended courses](https://www.linkedin.com/learning/collections/6574824059899559936?u=2223545)

## Hosting

Here are some free options for Web hosting suitable for your CMS sites.

*   [SiteGround](https://www.siteground.com/studentsprogram) (sign up for a free account with your JCU email, but if you have used their free offer before, you can not use it again without paying).  
    Features one-click WordPress and Joomla installations.  
    See: [how to set up SSH](https://www.siteground.com/tutorials/ssh)
*   [AWS - Amazon Web Services](https://aws.amazon.com/education/awseducate) (and [some tips about using the free tier](http://www.hackpundit.com/aws-free-tier-usage-facts/))
*   [Digital Ocean - free via this GitHub Education Pack](https://education.github.com/pack)
*   [Google Cloud Platform](https://cloud.google.com/free)  
    Google have provided student coupons worth $50 USD: [Student Coupon Retrieval Link here](https://google.secure.force.com/GCPEDU?cid=W4S6Bwqnr2WZ2wcC7Y%2FwnVCFzPxn5QKxcriONv16zLlPb8lzjNCOd3gH%2FMXY6Wb%2B)    
    You will be asked for a name and email address, which needs to match the @my.jcu.edu.au domain. An email will be sent to you to confirm these details before a coupon is sent to you. 

## Vagrant for VMs
[Vagrant](http://vagrantup.com) is a fabulous tool for configuring and running Virtual Environments on your local computer. To use it, you will need [VirtualBox](https://www.virtualbox.org/).

Here are some things to get started with (install):

*   First, [here's a good overview of Vagrant, VVV and VV](https://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/)
*   3 popular Vagrant configurations for Wordpress are:
    *   WPDistillery: [https://wpdistillery.org/](https://wpdistillery.org/) (uses ScotchBox)
    *   Lindsay's version of WPDistillery customised to use http://localhost:8080 for use in JCU's Mac labs: [https://github.com/lindsaymarkward/WPDistillery](https://github.com/lindsaymarkward/WPDistillery)
    *   VCCW: [http://vccw.cc/](http://vccw.cc/)
    *   VVV: [https://github.com/Varying-Vagrant-Vagrants/VVV](https://github.com/Varying-Vagrant-Vagrants/VVV) and VV Site Wizard: [https://github.com/bradp/vv](https://github.com/bradp/vv), Add-on Dashboard for VVV: [https://github.com/topdown/VVV-Dashboard](https://github.com/topdown/VVV-Dashboard)
*   Here's Lindsay's [Vagrant project for running WordPress on AWS](https://github.com/lindsaymarkward/awswordpress) (see the README for more details)
*   **WordMove**: a handy tool for copying (deploying) from your Vagrant localhost environment to another (staging/production) site: [https://github.com/welaika/wordmove](https://github.com/welaika/wordmove)  
    You install this IN Vagrant - after `vagrant ssh`  

    **Note:** if you are using VVV with ruby 2.4, you need to run `rvm group add rvm "$USER"` then log out and back in again _before_ installing wordmove.  
    If you get an error something like `"sql_adapter.rb:44:in gsub!': invalid byte sequence in US-ASCII"`, edit your `.profile` file as described in the [Wordmove wiki](https://github.com/welaika/wordmove/wiki/invalid-byte-sequence-in-UTF-8-while-pushing---pulling-db)</div>

*   Mac GUI for managing Vagrant boxes: [http://vagrantmanager.com](http://vagrantmanager.com)
*   And a popular Vagrant box for a more generic Web server (LAMP stack; no CMS installed): [https://github.com/scotch-io/scotch-box](https://github.com/scotch-io/scotch-box)

## Development and Deployment Workflows

Here are some useful articles about WordPress development-deployment workflows:

*   [https://zach-adams.com/2014/09/ultimate-wordpress-development-workflow/](https://zach-adams.com/2014/09/ultimate-wordpress-development-workflow/) (Vagrant (VVV) and WordMove)
*   [http://roketco.com/log/the-ultimate-workflow-guide-for-teams-building-wordpress-sites-with-acf-timber-foundation-and-local-machines-with-remote-servers-through-vagrant-and-git/](http://roketco.com/log/the-ultimate-workflow-guide-for-teams-building-wordpress-sites-with-acf-timber-foundation-and-local-machines-with-remote-servers-through-vagrant-and-git/) (which references the WP-Sync-DB plugin: [https://github.com/wp-sync-db/wp-sync-db](https://github.com/wp-sync-db/wp-sync-db))

## Database Tools

*   [(Mac only) Sequel Pro](https://www.sequelpro.com/)
*   [(Windows and Mac) MySql Workbench](https://dev.mysql.com/downloads/workbench)

## Project Management

* [Trello](https://trello.com)
* [GitHub Projects](https://github.com/features/project-management/)
* [Atlassian tools like Jira](https://www.atlassian.com/software/free)
