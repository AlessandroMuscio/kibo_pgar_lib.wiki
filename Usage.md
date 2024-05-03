# Usage

The first thing to know about any library, I think is how to use it in your code. This library isn't any different from any other library you'll install with `pip`, so after doing that it will be available for you to use it in your code.

Now, that can be multiple ways to `import` it. You can decide to specifically import what you need, for example, if you only need the `Menu` class from the `menu` submodule, you'll just do:

```python
from kibo_pgar_lib.menu import Menu
```

And there you go.

**_Note_**: It's not necessary to specify the submodule, you can just do `from kibo_pgar_lib import Menu` and it'll work the same, but I want it's more clear to specify the submodule to avoid confusion.

With that said, there is another way of importing that I think it's for the best: giving the library an **alias**.

In fact, you can do:

```python
import kibo_pgar_lib as kibo
```

With this the library will be referenced as `kibo` and you could use it like this:

```python
menu: kibo.Menu = kibo.menu(...)
```

The main reason I think this is best it's because if someone else, aside from you or your team, looks at the code it is **crystal clear** which parts are from what module and/or external library. The alias part is optional, i think it just a better and more concise way instead of writing:

```python
menu: kibo_pgar_lib.Menu = kibo_pgar_lib.menu(...)
```

### Attention!

With that said, all the _code examples_ shown in this wiki are all gonna assume that the library is being imported using this alias.