<p id="wiki-perex">Implementation of <a href="https://doc.nette.org/en/forms/rendering#toc-renderer">form renderer</a> for framework <a href="https://getbootstrap.com">Bootstrap</a>.</p>

It is available for Bootstrap version [3](https://getbootstrap.com/docs/3.4/css/#forms) and [4](https://getbootstrap.com/docs/4.6/components/forms/).

## Usage
When you creating new form set it like this:

```php
<?php
$form = new \Nette\Forms\Form;

// for actual stable version of Bootstrap (currently Bootstrap 4)
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap);

// for Bootstrap 3
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap3);

// for Bootstrap 4
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap4);
```
