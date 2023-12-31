---
title: "ReactJS Basics DOM vs Virtual DOM"
description: "Understand DOM vs Virtual DOM and master state management."
thumbnail: "https://w0.peakpx.com/wallpaper/944/506/HD-wallpaper-react-hacker-programming-javascript-python-coder-software-coding-computer-science-css-web-design-html-linux-html5-programmer-laptop-tech-php-developer.jpg"
date: "2023-12-28T23:36:27.000Z"
categories:
  - language
  - programming
authors:
  - luannzin
---

# Demystifying ReactJS: A Beginner's Guide to Key Concepts

## Introduction

Embarking on the journey of learning ReactJS may initially feel like entering a realm of confusion, filled with new concepts and structures. However, by taking a clear path and understanding the fundamentals in a simplified manner, your perspective on this library can undergo a significant transformation. Before diving into the code, it's essential to grasp some theoretical concepts that lay the foundation for ReactJS development.

## 1. DOM vs Virtual DOM

The Document Object Model (DOM) represents the HTML structure of a page in a tree-like form. Understanding this basic concept is crucial. However, React introduces a game-changer called the Virtual DOM. It creates two copies of the real DOM: the "updated" and the "initial."

![ReactJS DOM](https://media.licdn.com/dms/image/D4D12AQG6_Ve7J_70QA/article-inline_image-shrink_1500_2232/0/1698665515642?e=1709164800&v=beta&t=tZPs8BWr3AglsRYCuKQBQlNHnJQn9noJmj5dBTSWp24)

### How React Manages Interface Updates:

1. The Virtual DOM "initial" is modified first.
2. It is then compared to the "updated" Virtual DOM.
3. If differences are found, React triggers a "state change."
4. Finally, it updates the element in the real DOM.

This concept is fundamental for comprehending how React efficiently manages interface updates.

![ReactJS Interface Updates](https://media.licdn.com/dms/image/D4D12AQHDZ7ZL1cWfxw/article-inline_image-shrink_1000_1488/0/1698665497431?e=1709164800&v=beta&t=sAZo6Qj60JuP7papAEbcQl5_bgo4AC6BL0LcyCQF_Dk)

## 2. Understanding State

Before delving into the concept of state, let's address a common issue. Consider the following code:

```jsx
import React from "react";

export default function Home() {
  let counter = 0;

  function increaseCounter() {
    counter = counter + 1;
    console.log(counter);
  }

  function decreaseCounter() {
    counter = counter - 1;
    console.log(counter);
  }

  return (
    <>
      <button onClick={() => decreaseCounter()}>-</button>
      {counter}
      <button onClick={() => increaseCounter()}>+</button>
    </>
  );
}
```

Surprisingly, this code won't behave as expected. Despite updating the `counter` variable, the interface doesn't reflect these changes. This is because the "Home" component needs to be re-rendered to display the new `counter` value. Here's where the concept of state comes in.

Let's modify the code to use state:

```jsx
import React, { useState } from "react";

export default function Home() {
  const [counter, setCounter] = useState(0);

  function increaseCounter() {
    setCounter(counter + 1);
    console.log(counter);
  }

  function decreaseCounter() {
    setCounter(counter - 1);
    console.log(counter);
  }

  return (
    <>
      <button onClick={() => decreaseCounter()}>-</button>
      {counter}
      <button onClick={() => increaseCounter()}>+</button>
    </>
  );
}
```

Now the code works, and the component is re-rendered. By using state, React understands that the element has changed, triggering the re-render. The `setCounter` function takes care of this behind the scenes. However, if you check the console, you'll notice that the log seems somewhat delayed. This happens because `setState` only updates the value after the function scope ends, and since the console is within the same scope, it logs the old value.