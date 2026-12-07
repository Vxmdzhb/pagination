# astrx/pagination

Page numbers and links for long lists.

A component of [AstrX](https://github.com/Vxmdzhb/astrx), the PHP framework for server-rendered sites
that work without JavaScript. It used to live in
[`astrx/framework`](https://github.com/Vxmdzhb/framework); this repository carries its history over.

Depends on: [`astrx/http`](https://github.com/Vxmdzhb/http).

It also ships the page-links element every list uses, as the captcha package
ships the captcha: the template partial `partials/pagination` and its words
(en, it). A controller puts one item in a section and the template renders
the partial inside it:

```php
$ctx->set('list_pager', Pagination::pagerFor($page, $pageCount, fn(int $p): string => $urlFor($p)));
// or, from a Pagination built from the request:
$ctx->set('list_pager', $pagination->withTotal($total)->pager($urlFor));
```

```
{{#list_pager}}{{> pagination}}{{/list_pager}}
```

It shows first, previous, the pages around the current one, next and last,
and nothing when there is only one page. The site maps `pagination` to the
partial and sets its words (`pagination_first`, …) on every page.

AstrX isn't on Packagist and doesn't tag versions: you install from each
repository's `main`, and your `composer.lock` pins the exact commit. Tell
Composer where to find the package and the AstrX packages it depends on:

```json
{
    "minimum-stability": "dev",
    "prefer-stable": true,
    "repositories": [
        { "type": "vcs", "url": "https://github.com/Vxmdzhb/pagination" },
        { "type": "vcs", "url": "https://github.com/Vxmdzhb/result" },
        { "type": "vcs", "url": "https://github.com/Vxmdzhb/http" }
    ]
}
```

Then:

```sh
composer require astrx/pagination:dev-main
```

Issues and pull requests are welcome here. [AstrX](https://github.com/Vxmdzhb/astrx) is the site
that puts all the packages together.

## License

Released under the [Do Whatever License](LICENSE), with a code of conduct
in the same spirit: [CODE_OF_CONDUCT](CODE_OF_CONDUCT).
