<div class="jumbotron jumbotron-header">
	<h1 class="page-header display-3">Bootstrap renderer</h1>
	<p>Implementation of <a href="https://doc.nette.org/en/2.4/form-rendering#toc-default-renderer">form renderer</a> in <a href="https://doc.nette.org/en/2.4/forms">Nette Forms</a> for framework <a href="https://getbootstrap.com">Bootstrap</a>.</p>
</div>

It is available for Bootstrap version 3 and 4.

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
