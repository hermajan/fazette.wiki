# Fa macro
This macro is for template engine [Latte](https://latte.nette.org/) and it can render [Font Awesome](https://fontawesome.com/) icon.

## Installation
* If you use [Nette](https://nette.org/), add to `config.neon` this:
```neon
latte:
	macros:
		- Fazette\Latte\Fa
```

* If you use only [Latte](https://latte.nette.org/), install it like this:
```php
<?php
$latte = new Latte\Engine;
$latte->onCompile[] = function(\Latte\Engine $engine) {
	\Fazette\Latte\Fa::install($engine->getCompiler());
};
```

## Usage
For example rendering icon [fa-car](https://fontawesome.com/icons/car?style=solid), use:

* `{fa car}` for Font Awesome 4
* `{fa s, car}` for Font Awesome 5

Macro renders this: <img src="https://raw.githubusercontent.com/wiki/hermajan/fazette/car.svg" style="height:20px" alt="Car">

You can use some more arguments, just look for [examples in tests](https://github.com/hermajan/fazette/tree/master/tests/latte/fa).
