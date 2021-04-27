# usage 1: 
### passing the value directly in setState

```php
class CustomComponent extends Component{
    var $state = ['counter' => 1];
    
    function componentDidUpdate($prevState, $currState){} //run only when there's state update
    
    function render(){
        $counter = $this->state->counter;
        
        return new div([ 
            new div("my state: $counter"),
            new button("increment state", ['onclick'=> "phpReact.setState('$this->id', {test: ".($counter+1)."})"]) //in setState must pass the id
        ], ['id'=> $this->id]); //must add id to generated component id
    }
}
```

# usage 2: 
### using old state
```php
class CustomComponent extends Component{
    var $state = ['counter' => 1];
    
    function componentDidUpdate($prevState, $currState){} //run only when there's state update
    
    function render(){
        $counter = $this->state->counter;
        
        return new div([ 
            new div("my state: $counter"),
            new button("increment state", ['onclick'=> "phpReact.setState('$this->id', {counter: prevState => prevState.counter +1 })"]) //in setState must pass the id
        ], ['id'=> $this->id]); //must add id to generated component id
    }
}
```

#hook after state changed
//document.getElementById("myBtn").disabled = true;
```php
class CustomComponent extends Component{
    var $state = ['counter' => 1];
    
    function componentDidUpdate($prevState, $currState){} //run only when there's state update
    
    function render(){
        $counter = $this->state->counter;
        
        return new div([ 
            new div("my state: $counter"),
            new button("increment state", ['onclick'=> "this.disabled=true; phpReact.setState('$this->id', {counter: prevState => prevState.counter +1 }, ()=> this.disabled=false)"]) //in setState must pass the id
        ], ['id'=> $this->id]); //must add id to generated component id
    }
}
```
