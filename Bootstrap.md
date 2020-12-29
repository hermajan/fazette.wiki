# Bootstrap renderer

This is an implementation of [form renderer](https://doc.nette.org/en/2.4/form-rendering#toc-default-renderer) in [Nette Forms](https://doc.nette.org/en/2.4/forms) for framework [Bootstrap](https://getbootstrap.com). It is available for version 3 and 4.

## Usage
When you creating new form set it like this:

```php
<?php
$form = new \Nette\Forms\Form;

// for actual stable version of Bootstrap (currently Bootstrap 4)
$form->setRenderer(new \Fazette\Renderers\Bootstrap);

// for Bootstrap 3
$form->setRenderer(new \Fazette\Renderers\Bootstrap3);

// for Bootstrap 4
$form->setRenderer(new \Fazette\Renderers\Bootstrap4);
```
