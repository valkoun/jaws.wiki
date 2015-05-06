# Introduction

Jaws uses its own template engine to generate output (i.e. HTML, JS, CSS, SVG, etc) from template files using a very simple and straight forward syntax. All processing (loops, if-then-else logic) and variable formatting is done via PHP in the Jaws code, which leads to better separation of layout and code, and a complex template syntax doesn't have to be learned. Template files can be any type of text file: HTML, JS, CSS, SVG, etc. In its simplest form, an example of an HTML template might look like the following:

    `<!-- BEGIN layout -->
    <!DOCTYPE html>
    <html lang="{site-languages}">
    <head>
        <title>{site-title}</title>
    </head>
    <body>
        <div id="main"><!-- BEGIN main -->{main-content}<!-- END main --></div>
        <div id="sidebar"><!-- BEGIN sidebar -->{sidebar-content}<!-- END sidebar --></div>
        <div id="footer"><!-- BEGIN footer -->{footer-content}<!-- END footer --></div>
    </body>
    </html>
    <!-- END layout -->`

For most users, only these static template files need to be edited, and the Jaws code that loads the templates does the rest of the work. But for demonstrative purposes we can show how Jaws loads templates.

At run-time, Jaws instructs the template engine to load this template file, repeat blocks, fill in variable values and output the complete template, in the case above, an HTML page. Some example Jaws code that loads this template file might look like the following:

    `// Initialize and load the template file
    $tpl = new Jaws_Template('/templates/');
    $tpl->Load('sample_template.html');
    
    // "layout" block, SetBlock() opens blocks, ParseBlock() closes them 
    $tpl->SetBlock('layout');
    $tpl->SetVariable('site-languages', $site_languages);
    $tpl->SetVariable('site-title', $site_title);
    
    // "main" block, notice the path-like strings for nested blocks
    $tpl->SetBlock('layout/main');
    $tpl->SetVariable('main-content', $main_content);
    $tpl->ParseBlock('layout/main');
    
    // "sidebar" block, blocks can be repeated to concatenate content 
    // $sidebar_gadgets = array of gadgets to add to sidebar;
    foreach ($sidebar_gadgets as $gadget_content) {
    $tpl->SetBlock('layout/sidebar');
    $tpl->SetVariable('sidebar-content', $gadget_content);
    $tpl->ParseBlock('layout/sidebar');
    }

    // "footer" block, here we load a template into the template
    $tpl->SetBlock('layout/footer');

    // Initialize another template used for the "footer" section
    // The "sample_footer.html" file is not shown for simplicity's sake.
    $footer_tpl = new Jaws_Template('/templates/');
    $footer_tpl->Load('sample_footer.html');
    $footer->SetBlock('footer');
    $footer->SetVariable('footer_copyright', "Site owner, 2013");
    $footer->ParseBlock('footer');
    $footer_content = $footer_tpl->Get();
    
    $tpl->SetVariable('footer-content', $footer_content);
    $tpl->ParseBlock('layout/footer');
    
    // Parse the first block we opened.             
    $tpl->ParseBlock('layout');
    return $tpl->Get();`

## Details

Jaws-based applications typically output one single document type (i.e. an HTML page), and that one single document can be built from many different templates. For example, by going through a URL request we can visualize how multiple templates can be combined to output a typical HTML page. Take the following URL:

`http://my.jaws.site/index.php?gadget=Blog&action=ViewDate&day=2&month=3&year=2013`

Here's what happens in this request:

  1. Jaws initializes the Layout, which manages and displays all templates we'll use for this request and loads the theme's default template.
  2. The ViewDate action of the Blog gadget is executed, which loads its own template, and lists the entries posted on the day, month and year requested. The template output of ViewDate is then added to the Layout.
  3. The Layout then looks for and adds any other gadget templates that need to be added for this URL request. This includes Layout Actions of gadgets that have been dragged and dropped onto the Layout via the Control Panel.
  4. Finally, once everything that needs to be shown for this request is added to the Layout, the combined Layout is output to the browser.