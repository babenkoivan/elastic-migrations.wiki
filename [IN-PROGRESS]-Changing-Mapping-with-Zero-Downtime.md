At some point, you might want to change the mapping of an existing index. As you probably already know, it's not possible to modify an existing field type, you can only add a new field. This problem is usually solved in few steps:

* Create a new index with the desired mapping.
* Import the data in the new index.
* Create an alias for the new index with the same name as the initial index.
* Drop the initial index.

Let's see how this can be done with [Elastic Migrations](https://github.com/babenkoivan/elastic-migrations) and [Elastic Scout Driver](https://github.com/babenkoivan/elastic-scout-driver). Imagine, that we want to alter a text field `title` of the index `books` to a keyword type. The first thing we need to do is to prepare our `Book` model:

```php
class Book extends Model
{
    use Searchable;
    
    public static $searchableAs;

    public function searchableAs()
    {
        return config('scout.prefix') . (self::$searchableAs ?? $this->getTable());
    }
}
```

This step is necessary to be able to switch the index on the fly. You can extract this functionality in a trait or use a different approach to achive the same result.

Next step is to create a migration file:

```php
php artisan elastic:make:migration zero_downtime
```

By following the procedure, we begin the process by creating a new `books_v2` index in the `up` method:

```php
Index::create('books_v2', static function (Mapping $mapping, Settings $settings) {
    $mapping->keyword('title');
});
```

// todo