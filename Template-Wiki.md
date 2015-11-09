The idea is to have a wiki-like system that can hold an (almost) infinite number of pages - certainly more than we have physical storage for. To make this possible, we make use of the fact that many of the pages share stuff in common and can hence be automatically generated, in full or in part.

When we ask for a page, instead of looking it up in a database we look it up in a function. This function is called the master page function (although there might be separate master functions for different backends such as Coq, Agda etc).

The master function is part of the wiki and can be edited, though you'd rarely want to do that. Instead what it would do is look up the type of the resource requested (so if you're requesting "4", the type would be "nat"). It would then look up the type in the "template page function", and then evaluate the result in the context of the original expression.

We have pseudocode for this!

    master_page_function :: String -> HTML
    master_page_function str =
      let (expr, typ) = coqCheck str in
      let template = template_function typ in
      evaluate template {lookup_string = str, it = expr}

And what about template_function?

    template_function :: Type -> Template
    template_function typ =
      let customizations = dbLookup typ in
      partially_evaluate master_template {typ = typ, sections = customizations}

The master_template would look something like this:

    # {it}
    Redirected from {lookup_string} --if it /= lookup_string
    {sections.top}
    Type: {typ}
    ## Computed value
    {coqCompute it}
    --
    {sections.main}
    Coq {coqVersion}
