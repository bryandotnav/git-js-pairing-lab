# Grade Report

## Final Score: 9/10 (90%)

### Function-by-Function Breakdown

#### 1. `fiveToOneHundred` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Console logs all numbers from 5 to 100
- Clean implementation using arrow function

#### 2. `multiplesOfThree` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Console logs all positive multiples of 3 up to 100
- Correct use of modulo operator

#### 3. `multiplesOfThreeOrFive` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Console logs all numbers up to 100 that are multiples of 3 OR 5
- Perfect use of logical OR operator

#### 4. `untilNum` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes an integer parameter
- ✅ Console logs all numbers from 1 to that number
- Includes proper test cases

#### 5. `multiply` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes two number parameters
- ✅ Returns the product of the two numbers
- Clean implementation with good test cases

#### 6. `add` - **0/1** ❌
- ✅ Function exists and is named correctly
- ✅ Takes two number parameters
- ❌ Uses `console.log()` instead of `return`
- ❌ Missing logic to triple the sum when both numbers are the same
- **Major Issues:**
  1. Function doesn't return a value (uses `console.log` instead)
  2. Doesn't implement the "if equal, triple the sum" requirement

**What's wrong:**
```javascript
// Current (WRONG):
const add = (num, num2) => {
    let total = num + num2
    console.log(total);  // ❌ Wrong method
};

// Should be:
const add = (num, num2) => {
    let total = num + num2;
    if (num === num2) {
        return total * 3;  // ✅ Triple if same
    }
    return total;  // ✅ Regular sum if different
};
```

#### 7. `isNegative` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes a number parameter
- ✅ Returns true if number is negative, false if positive
- Correct logic (though could be simplified)

#### 8. `triangleArea` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes height and base parameters
- ✅ Returns the area of the triangle (height × base ÷ 2)
- Correct formula

#### 9. `betweenTwentyAndFourty` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes a number parameter
- ✅ Returns true if number is between 20 and 40 (exclusive)
- ✅ Returns false for 20 and 40 (boundary values)
- Correct use of logical AND operator

#### 10. `largest` - **1/1** ✅
- ✅ Function exists and is named correctly
- ✅ Takes three number parameters
- ✅ Returns the largest of the three values
- Well-structured if-else chain

---

## Summary

**Total Score: 9/10 (90%)**

# Code Review Feedback

## Overall Assessment

**Strong work!** You scored **9/10 (90%)**, with only one function needing fixes. Your code demonstrates solid understanding of JavaScript fundamentals, including loops, conditionals, and functions. With one small fix, you'll have a perfect score!

---

## 🚨 Critical Issue - Function 6: `add`

### The Problem

**Current Code (Lines 63-66):**
```javascript
const add = (num, num2) => {
    let total = num + num2
      console.log(total);  // ❌ Two major errors here
  };
```

### Issue #1: Using `console.log()` Instead of `return`

This is a fundamental distinction in JavaScript:

**`console.log()`** - Displays output for you to see
```javascript
const add = (num, num2) => {
    let total = num + num2;
    console.log(total);  // Shows the value
};

let result = add(5, 3);
console.log(result);  // Prints: undefined (not 8!)
```

**`return`** - Sends a value back from the function
```javascript
const add = (num, num2) => {
    let total = num + num2;
    return total;  // Gives back the value
};

let result = add(5, 3);
console.log(result);  // Prints: 8 ✅
```

**The Rule:** When instructions say a function "**returns**" something, you MUST use the `return` keyword.

---

### Issue #2: Missing the "Triple Sum" Logic

The requirement states:
> "But if the two values are the same, return **triple their sum**!"

Your function doesn't check if the numbers are equal or triple the sum. Let's see what should happen:

**Test Cases:**
```javascript
add(2, 4)     // Different numbers: return 6 (just 2 + 4)
add(5, 5)     // Same numbers: return 30 (because (5+5) * 3 = 10 * 3 = 30)
add(6, 6)     // Same numbers: return 36 (because (6+6) * 3 = 12 * 3 = 36)
add(10, -5)   // Different numbers: return 5 (just 10 + -5)
```

---

### The Solution

**Option 1 - Clear and Readable:**
```javascript
const add = (num, num2) => {
    let total = num + num2;
    
    if (num === num2) {
        return total * 3;  // Triple the sum if both numbers are equal
    } else {
        return total;      // Regular sum if numbers are different
    }
};
```

**Option 2 - Using Ternary Operator:**
```javascript
const add = (num, num2) => {
    let total = num + num2;
    return (num === num2) ? total * 3 : total;
};
```

**Option 3 - Most Concise:**
```javascript
const add = (num, num2) => {
    return (num === num2) ? (num + num2) * 3 : num + num2;
};
```

All three solutions are correct! Choose the style that makes most sense to you.

---

## ✅ Functions That Are Perfect

### 1. `fiveToOneHundred` ✅
```javascript
const fiveToOneHundred = () => {
    for (let i = 5; i <= 100; i++) {
        console.log(i);
    }
}
```
**Great job!** Clean arrow function with proper loop structure.

### 2. `multiplesOfThree` ✅
```javascript
function multiplesOfThree() {
    for (let i = 1; i <= 100; i++) {
        if (i % 3 === 0) {
            console.log(i);
        }
    }
}
```
**Perfect!** Good use of modulo operator to check for multiples.

### 3. `multiplesOfThreeOrFive` ✅
```javascript
function multiplesOfThreeOrFive() {
    for (let i = 1; i <= 100; i++) {
        if (i % 3 === 0 || i % 5 === 0) {
            console.log(i);
        }
    }
}
```
**Excellent!** Correct use of the OR operator (`||`).

### 4. `untilNum` ✅
```javascript
function untilNum(n) {
    for (let i = 1; i <= n; i++) {
        console.log(i);
    }
}
```
**Perfect!** Takes a parameter and uses it correctly in the loop.

### 5. `multiply` ✅
```javascript
function multiply(a, b) {
    return a * b;
}
```
**Excellent!** Simple, clean, and correct. This is exactly how functions that return values should be written.

### 7. `isNegative` ✅
```javascript
const isNegative = (num) => {
    if(num < 0) {
        return true;
    } else if(num > 0) {
        return false;
    }
};
```
**Correct!** This works perfectly. 

**Optional Simplification:**
You could simplify this to:
```javascript
const isNegative = (num) => {
    return num < 0;
};
```
Or even:
```javascript
const isNegative = (num) => num < 0;
```

Both versions work because `num < 0` already evaluates to `true` or `false`. But your version is absolutely fine!

### 8. `triangleArea` ✅
```javascript
const triangleArea = (height, base) => {
    return (height * base / 2);
};
```
**Perfect!** Correct formula and proper use of return statement.

### 9. `betweenTwentyAndFourty` ✅
```javascript
const betweenTwentyAndFourty = (num) => {
    if(num > 20 && num < 40){
        return true;
    }
    return false;
};
```
**Excellent!** Correctly uses the AND operator (`&&`) to check both conditions. This properly excludes 20 and 40.

**Optional Simplification:**
Could be shortened to:
```javascript
const betweenTwentyAndFourty = (num) => num > 20 && num < 40;
```
But your version is clearer and easier to understand!

### 10. `largest` ✅
```javascript
const largest = (num1, num2, num3) => {
    if(num1 > num2 && num1 > num3){
        return num1;
    } else if(num2 > num1 && num2 > num3){
        return num2;
    } else if(num3 > num1 && num3 > num2){
        return num3;
    }
};
```
**Great logic!** Your if-else chain correctly identifies the largest number.

**Note:** You could also use `Math.max(num1, num2, num3)` for a shorter solution, but your approach shows good understanding of conditional logic!

---

## 💡 Key Concepts to Remember

### 1. `return` vs `console.log()`

**When to use `console.log()`:**
- When the instructions say "console logs" or "prints"
- For debugging (seeing what's happening in your code)
- Examples: Functions 1-4 in this lab

**When to use `return`:**
- When the instructions say "**returns**"
- When you need to give a value back from a function
- When other code needs to use the function's result
- Examples: Functions 5, 7, 8, 9, 10 in this lab

### 2. Reading Requirements Carefully

The `add` function had a special condition:
> "But if the two values are the same, return **triple their sum**!"

Always read the full requirement and make sure you implement all the special conditions!

---

## 🎯 What You Did Well

1. ✅ **Good mix of function styles** - You used both arrow functions and traditional functions
2. ✅ **Proper loop structures** - All your for loops are correctly written
3. ✅ **Good parameter usage** - Functions like `untilNum`, `multiply`, etc. properly use their parameters
4. ✅ **Testing your code** - You included function calls to test your implementations
5. ✅ **Clean formatting** - Code is readable with proper indentation
6. ✅ **Logical thinking** - Your `largest` function shows good problem-solving with if-else chains

---

## 📝 Action Items

**To get to 10/10, make this one fix:**

**Lines 63-66:** Replace the `add` function with:
```javascript
const add = (num, num2) => {
    let total = num + num2;
    if (num === num2) {
        return total * 3;
    }
    return total;
};
```

**Test it:**
```javascript
console.log(add(2, 4));    // Should print: 6
console.log(add(10, -5));  // Should print: 5
console.log(add(5, 5));    // Should print: 30
console.log(add(6, 6));    // Should print: 36
```

That's it! Just one function to fix.

---

## 📊 Score Breakdown

**Correctness:** 9/10 (90%)
- One function needs fixing

**Code Quality:** 8/10 (80%)
- Clean and readable
- Could use some simplification in places
- Good variable naming

**Problem Solving:** 9/10 (90%)
- Strong logical thinking
- Good understanding of loops and conditionals
- One requirement missed (the "triple if same" condition)

**Testing:** 9/10 (90%)
- Good test cases included
- Could have caught the `add` issue with more thorough testing

---

## 🚀 Next Steps

1. **Fix the `add` function** as described above
2. **Test thoroughly** - Make sure all test cases work
3. **Consider bonus problems** - You have the skills to tackle them!
4. **Review the difference between `return` and `console.log()`** to solidify this concept

---

## Final Thoughts

You're doing great! This is solid work with just one function needing attention. You clearly understand loops, conditionals, parameters, and basic function structure. The main learning point is understanding when to use `return` vs `console.log()` - this is a fundamental concept that you'll use constantly in JavaScript.

Once you fix the `add` function, you'll have a perfect 10/10! Keep up the excellent work! 💪

**Current Grade: 9/10 (90%)** 🎯


