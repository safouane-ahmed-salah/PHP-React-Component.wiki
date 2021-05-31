to register custom tag

```php
Component::registerTag('tag1');
Component::registerTag(['newtag1', 'newtag2']); //multiple html tags
```

to use it
```php
class App extends Component{
    function render(){
        return [
            new tag1('tag 1 content'),
            new newtag1('new tag 1 content'),
            new newtag2('new tag 2 content', ['id'=> 'newtag']),
            new newtag1(['prop1'=> 'hello']),
        ];
    }
}
```