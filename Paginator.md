<i id="wiki-icon">🔢</i>
<p id="wiki-perex">Control for paginating data using <a href="https://doc.nette.org/en/utils/paginator">Nette Paginator</a>.</p>

In presenter add component like this:
```php
/** @var \Fazette\Paginator\PaginatorFactory @inject */
public $paginatorFactory;

protected function createComponentPaginator(): \Fazette\Paginator\PaginatorControl {
	$paginator = $this->paginatorFactory->create(); // or $this->paginatorFactory->create("simple") for different template
//	$paginator->setTextable(false); // [optional, default=false] for showing text for previous and next page instead of arrows
//	$paginator->setTemplateFile(__DIR__."/template.latte"); // [optional, default="default"] for setting custom Latte template
	return $paginator;
}
```

In Latte template render PaginatorControl like this:
```latte
{control paginator}
```

In `action<Action>` or `render<View>` method of presenter paginate data like this:
```php
/** @var \Fazette\Paginator\PaginatorControl $paginatorControl */
$paginatorControl = $this->getComponent("paginator");

/** @var \Nette\Utils\Paginator $paginator */
$paginator = $paginatorControl->getPaginator();
$paginator->setItemsPerPage(10);

// with Nette Database Table selection
/** @var \Nette\Database\Table\Selection $selection */
$selection = ...
$paginator->setItemCount($selection->count());
$selection->limit($paginator->getItemsPerPage(), $paginator->getOffset());

// add paginated data to template for rendering
$this->getTemplate()->items = $selection;
```

Add translations of component strings. For example with [Contributte Translation](https://github.com/contributte/translation) in the [configuration](https://github.com/contributte/translation/blob/master/.docs/README.md#configuration) like this:
```neon
translation:
	dirs:
		- %vendorDir%/hermajan/fazette/src/locale
```
