to create a custom component you only need to extends `Component` class

```php
namespace React\Tag;
use React\Component;

class CustomComponent extends Component{
   function render(){
      return new dev('I am custom component');
   }
}
```

it is also allowed to have multiple component returned
```php
class CustomComponent extends Component{
   function render(){
      return [
        new dev('first component'),
        new dev('another component'),
      ];
   }
}
```

to render a component 
```php
echo new CustomComponent;

echo new CustomComponent([new dev('hello')], ['prop1'=> 'prop1_value']); //or with children and props
```