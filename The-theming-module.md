# TLDR

# Index

- [TLDR](#tldr)
- [Package](#package)
- [Theming with theming](#theming-with-theming)
    - [Effect on context](#effect-on-context)
    - [Effect on templates](#effect-on-templates)
    - [Enable theming](#enable-theming)
        - [Decorator](#decorator)
        - [Middleware](#middleware)
    - [Assigning themes to views](#assigning-themes-to-views)
    - [theming as a dependency](#theming-as-a-dependency)
- [Breadcrumbs](#breadcrumbs)


# Package

The module is called `theming` and can be found in the `dyc.modules` directory.

# Theming with theming

## Effect on context

`@theme()` adds a `'theme_config'` key with a dictionary containing information about, you guessed it, the specified theme to the `DynamicContent.config` dict. This 'theme_config' is basically a copy of the config.json file from the theme directory and is used to configure behaviour of the `@theme` decorator and others, such as `@commons.Regions`.

Additionally the decorator compiles a list of `'scripts'`, `'stylesheets'` and `'meta'`. Which are rendered into strings and attached to the DynamicContent.context dict with those keys to later be inserted into the template.

Basically it adds stylesheets based on the theme configuration.

## Effect on templates

The `@theme` decorator does not directly influence the name of the view, however it adds the themes `'template_directory'` as the first path in which to search for a matching template.

Since every theme defines its own classes etc. you should use one of the themes boilerplate templates when designing your own template.

## Enable theming

### Decorator

As you may have guessed already, theming a view, like just about anything else, requires a decorator. The decorator is called `dyc.modules.theming.theme`.

Full decorator signature:

```python
def theme(default_theme=dyc.includes.settings.DEFAULT_THEME):
    # ...
    pass # return wrapper function
```

The default_theme argument indicates which theme to attach if you don't attach a theme yourself. As that argument has a default value you can omit it when decorating the function **however** since the decorator expects this argument you still have to add empty parens like so:

```py
@mvc.controller_function(**options)
@theming.theme() # <- note the empty parens
def controller(dc_obj):
    pass
```

### Middleware

Alternative to using a decorator you can set the 'theme' option in the handler options. The `dyc.modules.theming.Middleware` will then take care of compiling the theme information.

```py
@mvc.controller_function(
    # ...
    theme='my_theme_name'
)
def controller(...):
    pass
```

The argument here can either be a bool or a theme name which to use as default theme. It works very similar to the decorator as in a previously set `'theme'` key takes precedence, the argument provided will be used as default, if the `'theme'` key has not been set by the controller function (if the argument is `True` the default theme from settings will be used) and if `'theme_config'` has been previously set no changes at all are made.

## Assigning themes to views

Inside a controller function that has been decorated with `@theme()` you can set the theme it should use by setting the `'theme'` key in the `config` dict of the `DynamicContent` instance.

Alternatively/Additionally you can provide a `default_theme` to the `@theme()` decorator, which will automatically set the `'theme'` key of the `config` dict, provided it has not been set already.

## theming as a dependency

You can use the theme_config for your own decorator, middleware or whatever. Simply call `theming.theme_dc_obj` with the `DynamicContent` istance as single argument. This is equivalent to the function being previously decorated with `@theming.theme()`. `theme_dc_obj` is a lazy function, it won't compile any theme information again if the `DynamicContent.config` dict already as a key `'theme_config'`.

# Breadcrumbs
