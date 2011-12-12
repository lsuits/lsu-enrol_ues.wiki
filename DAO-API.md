The DAO API is a convenience wrapper around common Moodle `$DB` calls.

## Why?

1. Making `global $DB;` statements everywhere gets old fast.
2. Convenience wrapper makes db optimized retrieval _explicit_ and _organized_.
3. Largely self-documenting.
4. Why not? A developer can choose not to use the API entirely, if they so desired.

## What's available?

The API consists of mostly `public static function`s for retrieval convenience.

- `upgrade`: Pass in a db anonymous object from one of Moodle `$DB->get_record` to upgrade to the class of choice.
- `get`: Retrieves a single object based on criterion
- `get_all`: Retrieves multiple objects based on criterion
- `get_select`: Retrieves multiple objects based on a select statement
- `delete`: Removes a single record
- `delete_all`: Removes all records that match criterion
- `count`: Returns a number based on criterion
- `count_select`: Returns a number based on select statement
- `update`: Mass update records with chosen fields based on criterion
- `update_select`: Mass update records with chosen fields based on criterion
- `save`: Stores object (non static)

## Examples

``` scala
$by_philip = array("firstname" => "Philip");

$count = ues_user::count($by_philip);

if ($count == 1) {
  $philip = ues_user::get($by_philip);
} else {
  $philip = ues_user::get($by_philip + array("lastname" => "Cali"));
}

$philip_two = $DB->get_record("user", $by_philip);

ues_user::upgrade($philip_two)->save();

$by_smith = array("lastname" => "Smith");

foreach (ues_user::get_all($by_smith) as $smith) {
  echo "$smith->firstname $smith->lastname<br/>";
  $smith->delete($smith->id);
}

// I think you get the idea
```