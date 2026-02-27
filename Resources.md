
> [!IMPORTANT]
> Check dates and versions on any of these resources to judge whether they are suitable for you.  
> Not everything that is "old" is useless.  
> Not everything will be right for your OS or experience or...  
> You are expected to make considered judgements by learning and trying a range of options.

## Learning Resources

[https://www.linkedin.com/learning/](https://www.linkedin.com/learning/) - here you will find most of the WordPress learning resources you will need in the subject, and more. Make sure that you schedule your time each week to watch and practise.  
[JCU details about accessing via SSO can be found here](https://www.jcu.edu.au/library/learn/linkedinlearning)

You can find lots of online resources. Consider the [ACS Newsletter (here's an article on DevOps)](https://ia.acs.org.au/content/ia/article/2021/devops--recruit-internally-and-upskill-.html) and other industry publications, sites, etc.

In addition to the technical learning like WordPress, web design, etc. the subject has a strong focus on employability.  
Take the time to learn what you need to make yourself more employable.

- [JCU's Employability Edge](https://www.jcu.edu.au/employability-edge)

For CP5637 Masters students: [https://www.linkedin.com/learning/custom-wordpress-plugins-design-develop-and-distribute](Custom WordPress Plugins: Design, Develop, and Distribute)

## Hosting

Here are some free options for Web hosting suitable for your CMS sites.

* [AWS - Amazon Web Services](https://aws.amazon.com/) - you can also [get an AWS Educate account](https://aws.amazon.com/education/awseducate)
* [WordPress on AWS Lightsail](https://aws.amazon.com/getting-started/hands-on/launch-a-wordpress-website/) - this is probably the quickest way to get started
* [Digital Ocean - free via this GitHub Education Pack](https://education.github.com/pack)
* [Microsoft Azure](https://azure.microsoft.com/en-us/free/students/) - with $100 credit for students
* [Google Cloud Platform](https://cloud.google.com/free)  
* For static (no PHP, no database) sites, you can use [GitHub Pages](https://pages.github.com/)
* [CloudAccess.net](https://www.cloudaccess.net) - Many students have found this the easiest hosting for assignment 1 with free Joomla and WordPress sites. (Use your JCU edu email address when you signup to get the free students program, otherwise your sites will expire after 30 days... Note: this has changed and you only get 30 days. Also, CloudAccess does not provide SSH access for the free plan, so it's not suitable for the main project.)

> [!WARNING]
> You must not use wordpress.com, which is a different system than the 'normal' one from [WordPress.org](https://wordpress.org) - it's not just a way to host a WordPress site.

## Local Environments

[WordPress has a page about installing WordPress locally on your own computer](https://wordpress.org/documentation/article/installing-wordpress-on-your-own-computer/)

### Docker

Our first recommendation for a local environment is [Docker](https://www.docker.com/).  
Docker differs from Vagrant (below) in that it does not create a full virtual machine/environment, but uses **containers** to provide parts of a development or production environment, and uses the base OS to provide the rest. You can find Docker containers for WordPress, NGINX, MySql, phpMyAdmin, etc. You can use Docker to create the same containers for both local and remote environments... which is one of the main advantages.

[Docker-Compose](https://docs.docker.com/compose) is how you want to run multiple containers at once in a single system. Don't do it manually.

[Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/wordpress/) - When you have docker and docker-compose installed, use the instructions (and `docker-compose.yml` file) here to run Wordpress, which should then be available at <http://localhost:8000>

[Here's a Docker blog post about running WordPress on AWS](https://www.docker.com/blog/deploying-wordpress-to-the-cloud/)

[WordPress Development with Docker: A Complete Setup Guide (2025)](https://dev.to/caffinecoder54/wordpress-development-with-docker-a-complete-setup-guide-24cb)


[DDEV](https://ddev.com/) - "DDEV handles Docker so you and your team can focus on your work" - includes preset for WordPress.

### Vagrant

Note that Virtualbox did not support Apple Silicon (M1 etc.) for a time and Vagrant+Virtualbox solutions for Apple Silicon are uncommon.

[Vagrant](http://vagrantup.com) is a tool for configuring and running Virtual Environments on your local computer. To use it, you will need [VirtualBox](https://www.virtualbox.org/) or another virtualisation provider like Parallels, VMWare.  

* VVV: [https://github.com/Varying-Vagrant-Vagrants/VVV](https://github.com/Varying-Vagrant-Vagrants/VVV). VVV is popular (lots of stars on GitHub) and up-to-date. It is good but more than we need for CP3402. It sets up multiple sites and is "ideal for developing themes and plugins as well as for contributing to WordPress core".
* [Here's a good blog post that introduces Vagrant, VVV and VV](https://webdevstudios.com/2015/01/14/getting-started-vagrant-vvv-local-development/). It's from 2015 so may be a bit out of date regarding specifics.

## Development and Deployment Workflows

Here are some useful articles about WordPress development-deployment workflows:

* [Paul Truong on creating a local WordPress environment with Lando](https://paultruong.dev/blog/create-a-local-wordpress-environment-with-lando/)
* [https://zach-adams.com/2014/09/ultimate-wordpress-development-workflow/](https://zach-adams.com/2014/09/ultimate-wordpress-development-workflow/) (Vagrant (VVV) and WordMove)
* [http://roketco.com/log/the-ultimate-workflow-guide-for-teams-building-wordpress-sites-with-acf-timber-foundation-and-local-machines-with-remote-servers-through-vagrant-and-git/](http://roketco.com/log/the-ultimate-workflow-guide-for-teams-building-wordpress-sites-with-acf-timber-foundation-and-local-machines-with-remote-servers-through-vagrant-and-git/) (which references the WP-Sync-DB plugin: [https://github.com/wp-sync-db/wp-sync-db](https://github.com/wp-sync-db/wp-sync-db))

There are some useful WordPress plugins to help with migration between sites, including:

* [All-in-One WP Migration and Backup](https://wordpress.org/plugins/all-in-one-wp-migration/)
* [WP Migrate Lite](https://wordpress.org/plugins/wp-migrate-db/)
* ... search the [plugin database](https://wordpress.org/plugins) for more and try some out

## Database Tools

* [Adminer](https://www.adminer.org/en/), which you can run as a Docker container
* [(Windows and Mac) MySql Workbench](https://dev.mysql.com/downloads/workbench)
* [(Mac only) Sequel Pro](https://www.sequelpro.com/)

<details>
<summary>
    <h2>Other - click to reveal</h2>
    <p>The resources in this last section are mostly out of date, so not very useful anymore. They are still here for reference and posterity. Some people may still find them useful.</p>
</summary>

[SiteGround hosting](https://www.siteground.com/studentsprogram) is only available free if you have NOT used their free offer before. Sign up for a free account with your JCU email. You may not use it for your group project.  
    Features one-click WordPress and Joomla installations.  
    See: [how to set up SSH](https://www.siteground.com/tutorials/ssh)

* [WPDistillery](https://github.com/flurinduerst/WPDistillery) uses ScotchBox with WordPress installed (also getting old)
* [vagrantmanager.com](http://vagrantmanager.com) - Mac GUI for managing Vagrant boxes
* [ScotchBox](https://github.com/scotch-io/scotch-box) - A popular (but somewhat out-of-date) Vagrant box for a more generic Web server (LAMP stack; no CMS installed)
* VCCW: [http://vccw.cc/](https://github.com/vccw-team/vccw)
* [https://github.com/welaika/wordmove](https://github.com/welaika/wordmove) - a handy command-line tool for copying (deploying) from your Vagrant localhost environment to other (staging/production) sites:  
    You install this IN your local environment - after `vagrant ssh`  

    **Note:** if you are using VVV with ruby 2.4, you need to run `rvm group add rvm "$USER"` then log out and back in again _before_ installing wordmove.  
    If you get an error something like `"sql_adapter.rb:44:in gsub!': invalid byte sequence in US-ASCII"`, edit your `.profile` file as described in the [Wordmove wiki](https://github.com/welaika/wordmove/wiki/invalid-byte-sequence-in-UTF-8-while-pushing---pulling-db)

[Here's Lindsay's Vagrant project for running WordPress on AWS](https://github.com/lindsaymarkward/awswordpress)  
This is not for local environments, but deploying on AWS. Everything you can do with this you can do directly on AWS (Console) but this uses Vagrant to automate things. See the README for more details including setting up AWS, passwordless SSH and Wordmove.

</details>