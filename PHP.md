# PHP Notes:
include in HTML:
- <?php ... ?>

vars: $varname

array opers:
- create: array(), or []
<br>$names = array("Alice", "Bob", "Charlie");
<br>$names = ["Alice", "Bob", "Charlie"];
- length: count(arr)
- delete: unset(arr, index)
- set/replace elem: arr[index] = ...
- append: array_push(arr, elem)
- sort: sort(arr) <- in place
- reverse sort: rsort(arr)

output to console: print, echo

string concat: with '.', e.g., $s = "ala"." ma "."Asa";

foreach loop (collection $coll): foreach ($coll as $item) ($item can be any var name)

string functions:
- strlen($s)
- substr($s, first, howmany)
- strtoupper($str)
- strtolower($str)

math:
- rand(from, to) <- works with integers only?
- round(num) - rounds down to nearest int
- round(num, dec) - rounds to 3 decimal digits
- M_PI - constant for pi

functions:

    function foo(args){
        return result; // optional
    }

classes:
- class xxx{}
- use public/private for members
- constructor: public function __construct(...)
- defining properties: public $yyy;
<br>   > referencing members: $this->yyy (no $ before yyy)
- methods: public function foo(...)
<br>   > calling methods: obj->foo()
- instantiating objects: var $x = new xxx(...);
- built-in functions for class checking:
   - is_a(obj, "classname")
   - property_exists(obj, "propname") -> no $ in propname
   - method_exists(obj, "methname") -> no $ in methname
- inheritance:
   - `class B extends A {...}`
   - overriding properties (can change type!):
```
    class Shape {
        $sides = true;
    }
    class Square extends Shape {
        $sides = 4;
    }
```
   - to prevent override: `final public function Foo {}`

- constants:
   - `const c = "whatever";` -> no $ in name
   - accessing - with :: (scope resolution operator): classname::constname, e.g.:
```
      class Ninja extends Person {
        const stealth = "MAXIMUM";
      }
      echo Ninja::stealth;
```
- static members:
   - `public static $var`, or `public static function foo{}`
   - accessed like constants, classname::staticname, e.g.:
```
    class Person {
      public static $isAlive = "Yep!"
      public static function greet() {
        echo "Hello there!";
      }
    }
    echo Person::$isAlive;
    Person::greet();
```
associative arrays:
- aka "maps"
- key-value pairs
- to create: $arr = array('key1' => val1, 'key2' => val2, ..., 'keyN' => valN);
- to access: $arr['key1']
- loop: 
```
    foreach ($arr as $key => $val){    // access to key & value
        echo $key.' ';
        echo $val;
    }
    foreach ($arr as $item){    // access to value only
        echo $item;
    }
```