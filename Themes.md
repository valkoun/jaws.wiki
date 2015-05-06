# Introduction

Themes determine the overall look and feel of Jaws applications. A theme consists of a uniquely named directory within the `/data/themes` directory containing stylesheets, images, and [template files](https://github.com/valkoun/jaws/wiki/Templates). A typical theme structure looks like the following: 

![Typical Theme Directory Structure](http://chart.googleapis.com/chart?cht=gv&chs=350&chl=graph%7Bnodesep=.1;ranksep=.2;edge%5Bdir=forward%5D;%22/%22%5Bshape=tab,color=%220%200%20.9%22%5D;%22/%22--%22/data%22;%22/data%22%5Bshape=tab,color=%220%200%20.9%22%5D;%22/themes%22%5Bshape=tab,color=%220%200%20.9%22%5D;%22/data%22--%22/themes%22;%22/THEME_NAME%22%5Bshape=tab,style=filled,color=%22.6%20.3%20.9%22%5D;%22/themes%22--%22/THEME_NAME%22;%22/images%22%5Bshape=tab,color=%220%200%20.9%22,fontcolor=%220%200%20.5%22%5D;%22/THEME_NAME%22--%22/images%22%5Bstyle=dashed,color=%220%200%20.6%22%5D;%22Theme%20images%22%5Bshape=plaintext,fontcolor=%220%200%20.4%22%5D;%22/images%22--%22Theme%20images%22%5Bstyle=dashed,dir=none,color=%220%200%20.6%22%5D;%22/resources%22%5Bshape=tab,color=%220%200%20.9%22,fontcolor=%220%200%20.5%22%5D;%22/THEME_NAME%22--%22/resources%22%5Bstyle=dashed,color=%220%200%20.6%22%5D;%22Theme%20resources%22%5Bshape=plaintext,fontcolor=%220%200%20.4%22%5D;%22/resources%22--%22Theme%20resources%22%5Bstyle=dashed,dir=none,color=%220%200%20.6%22%5D;%22/GADGET_NAME%22%5Bshape=tab,color=%220%200%20.9%22,fontcolor=%220%200%20.5%22%5D;%22/THEME_NAME%22--%22/GADGET_NAME%22%5Bstyle=dashed,color=%220%200%20.6%22%5D;%22Template%20overrides%22%5Bshape=plaintext,fontcolor=%220%200%20.4%22%5D;%22/GADGET_NAME%22--%22Template%20overrides%22%5Bstyle=dashed,dir=none,color=%220%200%20.6%22%5D;%22Info.php%22%5Bshape=plaintext,width=1.4%5D;edge%5Bdir=none%5D;%22/THEME_NAME%22--%22Info.php%22;%22layout.html%22%5Bshape=plaintext%5D;%22Info.php%22--%22layout.html%22;%22style.css%22%5Bshape=plaintext%5D;%22layout.html%22--%22style.css%22;%22blog.css%22%5Bshape=plaintext%5D;%22style.css%22--%22blog.css%22;%22logo.png%22%5Bshape=plaintext%5D;%22blog.css%22--%22logo.png%22;%22icon.png%22%5Bshape=plaintext%5D;%22logo.png%22--%22icon.png%22;%7D&.png)

***

## Details

Every theme requires at least three files: **Info.php**, **layout.html** and **style.css**, all other files/folders are optional.

### Info.php

**Info.php** is the configuration file with metadata that describes your theme. The following is an example Info.php:

    <?php
    /**
     * Theme configuration file to define name, description, license,
     * version, author and dependencies
     *
     * You are free:
     *
     * to Share - to copy, distribute and transmit the work
     * to Remix - to adapt the work
     *
     * Under the following conditions:
     *
     *  - Attribution. You must attribute the work in the manner 
     *    specified by the author or licensor (but not in any way
     *    that suggests that they endorse you or your use of the work).
     *  - Share Alike. If you alter, transform, or build upon this 
     *    work, you may distribute the resulting work only under the same,
     *    similar or a compatible license.
     *
     * @category   PackageConfig
     * @package    default
     * @author     Alan Valkoun <val...@gmail.com>
     * @copyright  2015 Alan Valkoun
     * @license    http://creativecommons.org/licenses/by-sa/3.0/legalcode
     */
    $info = array('name'    => 'default',
                  'desc'    => '',
                  'version' => '0.1.0',
                  'license' => 'CC-SA',
                  'authors' => array(
                                     array('lead', 'valkoun', 'Alan Valkoun', 'val...@gmail.com'),
                                     ),
                  'deps'    => array(),
                  );
    ?>

### layout.html

**layout.html** is the default HTML [template file](https://github.com/valkoun/jaws/wiki/Templates) for your theme and it uses the [Jaws Template language](https://github.com/valkoun/jaws/wiki/Templates). The following is an example layout.html:

    <!-- BEGIN layout --><!DOCTYPE html>
    <html lang="{site-languages}">
    <head>
            <meta charset="utf-8"/>
            <title>{site-title}</title>
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <meta name="author" content="{site-author}" />
            <meta name="keywords" content="{site-keywords}" />
            <meta name="description" content="{site-description}" />
            <meta http-equiv="content-language" content="{site-languages}" />
            <meta http-equiv="content-type" content="text/html; charset=utf-8" />
            <base href="{BASE_URL}" />
            <link rel="stylesheet" type="text/css" href="{THEME}style{.dir}.css" media="screen" />
            <link rel="stylesheet" type="text/css" href="{THEME}blog{.dir}.css" media="screen" />
            <!--[if lt IE 9]>
            <script src="http://html5shim.googlecode.com/svn/trunk/html5.js"></script>
            <![endif]-->
            <!-- BEGIN head -->{ELEMENT}<!-- END head -->
    </head>
    <body class="{bodyclass}">
    {edit-page-button}
    <div id="container">
                    <div id="first_header">
                            <!-- BEGIN first_header -->{ELEMENT}<!-- END first_header -->
                    </div>
                    <header>
                        <div id="top_header">
                            <h1><a href="{site-url}">{site-name}</a></h1>
                            <p>{site-slogan}</p>
                        </div>
                    </header>
                    <div id="header">
                            <!-- BEGIN header -->{ELEMENT}<!-- END header -->
                    </div>
                    <div id="main-section">
                        <section>
                            <article>        
                                <div id="main">
                                    {PAGE_TITLE}
                                    <!-- BEGIN main -->{ELEMENT}<!-- END main -->
                                </div>
                            </article>
                            <aside>
                                <div id="bar2">
                                    <!-- BEGIN bar2 narrow="yes" -->{ELEMENT}<!-- END bar2 -->
                                </div>
                            </aside>
                        </section>
                    </div>
                    <div id="footer">
                            <!-- BEGIN footer -->{ELEMENT}<!-- END footer -->
                    </div>
                    <footer>
                        <div id="sub_footer">
                            <span id="sub-footer-site"><p><strong>{site-name}</strong><br />{site-slogan}</p></span>
                            <span id="sub-footer-copyright"><p>Copyright &#169; {site-copyright}. All Rights Reserved.</p></span>
                        </div>
                    </footer>
    </div>
    {STATISTICS}
    </body>
    </html><!-- END layout -->

### style.css

**style.css** is the default CSS stylesheet for your theme. 