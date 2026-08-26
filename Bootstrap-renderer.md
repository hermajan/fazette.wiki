<i id="wiki-icon">🅱️</i>
<p id="wiki-perex">Implementation of <a href="https://doc.nette.org/en/forms/rendering#toc-renderer">form renderer</a> for framework <a href="https://getbootstrap.com">Bootstrap</a>.</p>

It is available for Bootstrap version [3](https://getbootstrap.com/docs/3.4/css/#forms), [4](https://getbootstrap.com/docs/4.6/components/forms/) and [5](https://getbootstrap.com/docs/5.3/forms/overview/).

## 🕹️ Usage
When you creating new form set it like this:

```php
<?php
$form = new \Nette\Application\UI\Form; // or \Nette\Forms\Form if you use standalone forms

// for actual stable version of Bootstrap (currently Bootstrap 5)
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap);

// for Bootstrap 3
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap3);

// for Bootstrap 3 horizontal form
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap3Horizontal);

// for Bootstrap 4
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap4);

// for Bootstrap 5
$form->setRenderer(new \Fazette\Forms\Rendering\Bootstrap5);
```
