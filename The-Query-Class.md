##WPExpress/Query


```php
// Usage Examples
use WPExpress\Query;
// Get all posts
$allPosts = Query::Post()->all()->get();

// Get N number of posts. For this case N = 10
// Note: Sticky posts will be prepend to the query as per WordPress standards
// Note: If limit is not set defaults to 10 using ***showposts*** parameter
$tenPosts = Query::Post()->limit(10)->get();

// Query posts by meta value
$somePosts = Query::Post()->meta('fieldName', 'value')->all()->get();
// Value can also be an array
$somePosts = Query::Post()->meta('fieldName', array( 'value', 'value2' ) )->all()->get();
// Exclude using operator not
$somePosts = Query::Post()->meta('fieldName', array( 'value', 'value2' ), 'not' )->all()->get();
```
