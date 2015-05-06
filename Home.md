***

Welcome to the community-contributed documentation home of the [Jaws Project](http://jaws-project.com). This is your one stop resource for everything Jaws - covering everything from initial setup, to advanced customization and API integration. If it's not here, it doesn't exist.

# Getting Started

### What is Jaws?

Jaws is a Framework and Content Management System for building dynamic web sites.

It aims to be User Friendly giving ease of use and lots of ways to customize 
web sites, but at the same time is Developer Friendly, it offers a simple and 
powerful framework to hack your own modules. Jaws is Free Software under the 
LGPL for core parts and GPL for the rest.

#### Definitions

Before diving into Jaws, you may find it useful to see the complete picture:

    * **Gadgets** A gadget is a utility that you can put on a webpage. Some example gadgets are Blog, Menu, Pages... Gadgets can be easily installed/uninstalled, managed and displayed where you want. Jaws comes with a lot of gadgets, and the Jaws Community has created many additional gadgets.
    * **Actions** are the activity that we want to take place (i.e: the Blog gadget allows you to view entries, to edit old ones, to comment on an entry, etc...). There are 4 main types of actions in Jaws:

        * **Normal Actions** are usually the main requests in a URL, i.e. the main purpose of a URL.
        * **Layout Actions** are like mini gadget utilities that can be dragged and dropped onto different sections of the layout.
        * **Admin Actions** are used for setting gadget admin properties.
        * **Standalone Actions** don't require the overhead of loading Jaws core or layout files, and can be used for custom API endpoints, or outputting raw data formats (such as XML, JavaScript, etc)
    * **Plugins** mainly modify the output of your site, and its behaviors can be combined with those of gadgets.
    * **Templates** are files that represent the output of a gadget. The Jaws Template language is straight forward and templates can be created from any type of text file: HTML, JS, CSS, SVG, etc.
    * **Themes** control the overall look and feel that will be displayed to the user: colors, fonts, the default template and so on. Jaws includes some cool themes, you can use them freely or use them as base for new ones. The Jaws Community has created many additional themes.

#### Dissecting a Jaws Link

Every link on a Jaws-based application follows the same format:

`http://jaws-application.com/controller.php?gadget=gadgetName&action=actionName&data1=value1&data2=value2` 

Let’s analyze it:

    * _controller.php_ is the controller that will execute the action. At the moment there are a couple of available controllers: **index.php** for the normal user, **admin.php** for the site admin and **rest.php** for REST API requests
    * _gadgetName_ determines what gadget has been activated
    * _actionName_ determines what action will be performed on the gadget
    * _data1_, _value1_, etc are possible data needed to execute the action.

To see this more clearly, we can take a real example:

`http://my.jaws.site/index.php?gadget=Blog&action=ViewDate&day=2&month=3&year=2013` 

In this link we tell Jaws to execute the **ViewDate** action in the **Blog** gadget. This action show us all entries posted on a concrete date, so we also need to send the desired date. We send the date including day, month and year parameters.

#### Some benefits of Jaws design are:

    * It’s easy add Gadgets to your site, with drag and drop layouts.
    * It’s easy to change all site presentation with themes and template overrides.
    * It's search engine and visitor-friendly by following best practices for web standards and built-in URL-rewriting.
    * It's easy to engage with your visitors with social connections, comments, forms and more.
    * It's easy to give access to who needs it with Access Control Lists
    * It supports most relational databases (MySQL, MySQLi, PostgreSQL, Oracle, MSSQL, SQLite and more).

***

### Community Contributions

Here you'll find repositories for community-contributed [Gadgets](https://github.com/valkoun/jaws/wiki/Gadgets), [Themes](https://github.com/valkoun/jaws/wiki/Themes) and [Plugins](https://github.com/valkoun/jaws/wiki/Plugins) that make the Jaws Project better.

***

### Jaws Documentation

We're also working on enhancing documentation for Jaws. Read the [User Documentation], or the [Developer Documentation]. 

***

### Downloading

You can get just the community-contributed [Gadgets](https://github.com/valkoun/jaws-gadgets), just the [Themes](https://github.com/valkoun/jaws-themes) or just the [Plugins](https://github.com/valkoun/jaws-plugins). 