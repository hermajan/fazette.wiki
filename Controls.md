<i id="wiki-icon">🎹</i>
<p id="wiki-perex">Custom input controls.</p>

## 📆 DateInput
Implementation of HTML 5 [date input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/datet). As a value you can set PHP [`\DateTimeInterface`](https://www.php.net/manual/en/class.datetimeinterface.php) or `null`.

Use it like this:
```php
<?php
$form = new \Nette\Forms\Form;

$form->addComponent(new \Fazette\Forms\Controls\DateInput("label"), "name");
```

As `"label"` set caption for [label](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label), as `"name"` set [input name attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name).

## 🗓️ DateTimeInput
Implementation of HTML 5 [datetime-local input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/datetime-local). As a value you can set PHP [`\DateTimeInterface`](https://www.php.net/manual/en/class.datetimeinterface.php) or `null`.

Use it like this:
```php
<?php
$form = new \Nette\Forms\Form;

$form->addComponent(new \Fazette\Forms\Controls\DateTimeInput("label"), "name");
```

As `"label"` set caption for [label](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label), as `"name"` set [input name attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name).

## ⌚ TimeInput
Implementation of HTML 5 [time input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/time). As a value you can set PHP [`\DateTimeInterface`](https://www.php.net/manual/en/class.datetimeinterface.php) or `null`.

Use it like this:
```php
<?php
$form = new \Nette\Forms\Form;

$form->addComponent(new \Fazette\Forms\Controls\TimeInput("label"), "name");
```

As `"label"` set caption for [label](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label), as `"name"` set [input name attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name).
