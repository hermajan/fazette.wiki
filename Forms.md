<i id="wiki-icon">🛠️</i>
<p id="wiki-perex">Utility classes for <a href="https://doc.nette.org/en/forms">Nette Forms</a>.</p>

## Label
Class `\Fazette\Forms\Label` provides methods for working with form labels.

### withFa
Returns HTML element for form label with Font Awesome icon.

Use it like this:
```php
$form->addText("name", \Fazette\Forms\Label::withFa("Your name", "user"));
```

You can also use Font Awesome 5 style and arguments:
```php
$form->addText("email", \Fazette\Forms\Label::withFa("E-mail", "s", ["envelope", "fw"]));
```

## Values
Class `\Fazette\Forms\Values` provides methods for handling form values.

### nullifyStrings
Changes form values from empty strings to `null`. It works recursively for arrays and objects.

Use it like this in your presenter:
```php
public function formSucceeded(\Nette\Application\UI\Form $form, $values): void {
    \Fazette\Forms\Values::nullifyStrings($values);
    // now all empty strings in $values are null
}
```
