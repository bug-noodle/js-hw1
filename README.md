# js-hw1

var is function-scoped and can be reassigned or redeclared.

var score = 10;
score = 20;
console.log(score);

let is block-scoped and can be reassigned, but cannot be redeclared in the same scope.

let score = 10;
score = 20;
console.log(score);

const is block-scoped and cannot be reassigned or redeclared after initialisation.

const score = 10;
console.log(score)
score = 20; (Shows Error:Immutable)

Objects and arrays declared with const can still be modified:
