```javascript
function Rectangle(length, width) {
    this.length = length;
    this.width = width;
}
Rectangle.prototype = {
    getArea : function() {
    return this.length * this.width;
    },
    toString : function() {
    return "[Rectangle : " + this.length + "x" + this.width + "]";
    }
};
// inherits from Rectangle
function Square(size) {
    this.length = size;
    this.width = size;
    console.log(111);
}
Square.prototype = new Rectangle();
//Square.prototype.constructor = Rectangle;
Square.prototype.toString = function() {
    return "[Square : " + this.length + "x" + this.width + "]";
};
var rect = new Rectangle(5, 10);
var square = new Square(6);


var square2 = Object.create(Square.prototype);




console.log(square2.constructor);
console.log(square2 instanceof Square );
console.log(square2 instanceof Rectangle );
console.log(square2 instanceof Object );


111
[Function: Object]
true
true
true
===========================






console.log("===========================");
//console.log(square.constructor);
//console.log(rect.getArea()); // 50
//console.log(square.getArea()); // 36
//console.log(rect.toString()); // [Rectangle : 5x10]
//console.log(square.toString()); // [Square : 6x6]
//console.log(rect instanceof Rectangle); // true
//console.log(rect instanceof Object);// true
//console.log(square instanceof Square); // true
//console.log(square instanceof Rectangle); // true
//console.log(square instanceof Object); // true

```

왜 때문에 
 `Square.prototype = new Rectangle();`
 `Square.prototype.constructor = Rectangle;`
구문이 필요한지 모르겠다..


# https://jsdev.kr/t/topic/4004/2 

정답의 가까운 말

난 아직 멀었다
