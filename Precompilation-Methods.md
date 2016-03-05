There are a multiple ways that RazorGenerator can generate the templates.

# Generator : MvcView

# Generator : MvcHelper

# Generator : Template
When a .cshtml has:
````
@* Generator : Template *@
````
the template will be generated as a basic class that can emit a string.

# Generator : WebPagesHelper

# Generator : WebPage

# Generator : MvcHelper

# Generator : MvcView

Specifying the namespace for a template
You can specify the namespace for a template by including the following at the top of your CSHTML file:
````
@*
  Namespace: SomeNamespace
*@
````

You can also help control the name of the class by using:
@*
GeneratePrettyNames: true
*@