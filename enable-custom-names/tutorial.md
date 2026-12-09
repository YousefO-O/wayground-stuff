# Enable Custom Names
Some of our teachers stop us from typing custom names in wayground.com (quiziz).
This file aims to help you enable custom names (Tho it definitely has to be appropriate!).

## Steps
Just follow these steps and it should work.
1. Open the developer console (right click > inspect).
2. hit ctrl+v. You will see a warning.
3. Type: 'allow pasting' and hit enter
4. Copy the following snippet, paste it, and hit enter
```js
const nameField = document.querySelector('.enter-name-field')
nameField.disabled = false
nameField.readOnly = false
```