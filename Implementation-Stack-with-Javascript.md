자바스크립트로 스택 구현하기

**이전문법**

```js
var Stack = (function(){
    let _stack = [];
    let _top = -1;

    return function _Stack(){
        this.push = function(num){
            _stack[++_top] = num;
        }

        this.pop = function(){
            if(this.empty()){
                throw Error('is empty');
                return;
            }
            delete _stack[_top];
            _stack.length = _top;
            _top--;
        }
        
        this.size = function(){
            return _top + 1;
        }

        this.peek = function(){
            return _stack[_top];
        }

        this.empty = function(){
            return _top === -1 ? true : false;
        }
    }
})();
```

**es6문법**

```js
const Stack = (() => {
    let _stack = [];
    let _top = -1;

    return class{
        push(num){
            _stack[++_top] = num;
        }

        pop(){
            if(empty()){
                throw Error('is empty');
                return;
            }
            delete _stack[_top];
            _stack.length = _top;
            _top--;
        }
        
        get size(){
            return _top + 1;
        }

        get peek(){
            return _stack[_top];
        }

        empty(){
            return _top === -1 ? true : false;
        }
    }
})();
```