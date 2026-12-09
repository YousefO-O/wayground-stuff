# Custom Names
Some of our teachers stop us from typing custom names in wayground.com (quiziz).
This file aims to give you a snippet to copy and run in the browser's console
so that you can enter a name (Tho it definitely has to be appropriate!).

## Steps
Just follow these steps and it should work.
1. Open the developer console (right click > inspect).
2. Type: allow pasting
3. Hit enter
4. Copy the following snippet:
```js
const nameField = document.querySelector('.enter-name-field')
nameField.disabled = false
nameField.readOnly = false
```
5. Paste the snippet into the developer console.
6. Hit enter.