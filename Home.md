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