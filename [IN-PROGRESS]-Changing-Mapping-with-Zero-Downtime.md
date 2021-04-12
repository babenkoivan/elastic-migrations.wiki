At some point, you might want to change the mapping of an existing index. As you probably already know, it's not possible to modify an existing field type, you can only add a new field. This problem is usually solved in few steps:

* Create a new index with the desired mapping.
* Import the data in the new index.
* Create an alias for the new index with the same name as the initial index.
* Drop the initial index.

Elastic Migrations package has everything you need to change an index mapping with zero downtime. Let's say we have an index `books` with a text field `title`, which we want to alter to `keyword`:

* Create a migration file.
```bash
php artisan elastic:make:migration zero_downtime
```
* Create a new index in the `up` method.
```php
Index::create('books_v2', static function (Mapping $mapping, Settings $settings) {
    $mapping->keyword('title');
});
```
* ...