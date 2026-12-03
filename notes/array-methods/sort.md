# Sorting arrays with sort
I learned to sort arrays of numbers, strings and objects with sort, and why numbers need a compare function.

## sorting an array of numbers
```js
const numbers = [1, 10, 8, 4, 5, 9, 7, 3, 6, 2];

// this way of sorting treats the number array lexicographically (as if they were strings)
// numbers.sort()

// example of the correct way to sort numbers
numbers.sort((a, b) => a - b);

console.log(numbers);
```

## sorting an array of strings alphabetically
```js
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.sort();

console.log(fruits);
```

## sorting an array of objects
```js
const products = [
    { id: 1, name: 'Keyboard', price: 250, active: true, category: 'pereferic' },
    { id: 2, name: 'Monitor', price: 1200, active: false, category: 'video' },
    { id: 3, name: 'Mouse', price: 90, active: true, category: 'pereferic' },
];

// from smallest to greatest price
products.sort((a, b) => a.price - b.price);

// from greatest to smallest id
// products.sort((a, b) => b.id - a.id)

console.log(products);
```
