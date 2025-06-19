<p id="wiki-perex">Macro for template engine <a href="https://latte.nette.org/">Latte</a> which can render <a href="https://fontawesome.com/"><i class="fab fa-font-awesome" aria-hidden="true"></i> Font Awesome</a> icon.</p>

## Installation
* If you use [Nette](https://nette.org/), add to `config.neon` this:

_For Latte 2 (versions < 1.0):_
```neon
latte:
	macros:
		- Fazette\Latte\Fa
```

_For Latte 3 (versions >= 1.0):_
```neon
latte:
	extensions:
		- Fazette\Latte\FaExtension
```


* If you use only [Latte](https://latte.nette.org/), install it like this:
```php
<?php
$latte = new \Latte\Engine;

// for Latte 2 (versions < 1.0)
$latte->onCompile[] = function(\Latte\Engine $engine) {
	\Fazette\Latte\Fa::install($engine->getCompiler());
};

// for Latte 3 (versions >= 1.0)
$latte->addExtension(new \Fazette\Latte\FaExtension);
```

## Usage
For example rendering icon [fa-car](https://fontawesome.com/icons/car?style=solid), use:

* `{fa car}` for Font Awesome 4
* `{fa s, car}` for Font Awesome 5

Macro renders this: <img src="https://raw.githubusercontent.com/wiki/hermajan/fazette/car.svg" height="20" alt="Car">

You can use some more arguments, just look for [examples in tests](https://github.com/hermajan/fazette/tree/master/tests/latte/fa).
