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
