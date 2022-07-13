Welcome to the Algorithms-Solutions wiki!
// How to find the missing number in an int array of 1 to 100 in JS
Overview
Consider an array of numbers from 1 to 100. In this array, duplicate elements are not allowed. Also, there is one number missing in this array. We will find that by following the steps provided below:

Step 1: Calculate the sum of numbers from 1 to 100 using the sum of natural numbers formula given below:

[n\frac{(n+1)}{2}]
[n 
2
(n+1)
​
 ]
Step 2: Find the sum of the values present in the array.

Step 3: Subtract the sum of the elements of the array from the sum of 1 to 100 numbers. We'll get the missing number as a result.
    
Let's check the below code
    
function findMissedNum(arrayOfNumbers, n = 100) {
    if(arrayOfNumbers.length === n) {
      console.log("no number is missed");
    }
    if(arrayOfNumbers.length < (n - 1) ) {
      console.log("more than one number is missed")
    }
    let totalSum = (n * (n+1)) / 2;
    let sumOfArray = 0;
    
    for(let i of arrayOfNumbers){
        sumOfArray += i;
    }
    
    return totalSum - sumOfArray;
}
// create an array with values 0 to 100
let arrayOfNumbers = Array.from( Array(101).keys())

// remove the 0th element 
arrayOfNumbers.shift();

// now the array will 1 to 100

// remove the value at index 51.(means remove 52 from the array)
arrayOfNumbers.splice(51, 1)

// now the array is 1 to 100 but without the number 51

let missedNum = findMissedNum(arrayOfNumbers, 100);
console.log("Missing Numbers are :", missedNum)