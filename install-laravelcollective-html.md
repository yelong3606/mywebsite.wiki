composer require "laravelcollective/html"

edit file config/app.php, add following

`Collective\Html\HtmlServiceProvider::class,`

`'Form' => Collective\Html\FormFacade::class,`
`'Html' => Collective\Html\HtmlFacade::class,`