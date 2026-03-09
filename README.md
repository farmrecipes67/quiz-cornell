# 🎓 Cornell Insider Quiz

![Cornell Campus](https://drive.google.com/uc?export=view&id=1puPP51NDRau0qOjzJG3QUyjF4cEvmIyE)

## About This Quiz

Think you know Cornell? This insider quiz tests your knowledge of campus traditions, history, famous alumni, hidden gems, and little-known facts that only true insiders would know.

**10 questions • 5 choices each • How well do you really know Cornell?**

## How to Use

### Questions
Check out [`questions.js`](./questions.js) for the full quiz with all 10 questions and their multiple-choice options.

### Answers
The answer key with explanations is in [`answers.js`](./answers.js) — no peeking until you're done! 👀

## Quick Start

```javascript
const { questions } = require('./questions');
const { answers } = require('./answers');

// Display a question
console.log(questions[0].question);
Object.entries(questions[0].choices).forEach(([key, val]) => {
  console.log(`  ${key}: ${val}`);
});

// Check answer
console.log(`Correct: ${answers[0].correct} - ${answers[0].explanation}`);
```

## Sample Question

> **The iconic list '161 Things Every Cornellian Should Do' nods to what specific campus feature?**
> - **A.** The number of steps up McGraw Tower to the chimes
> - **B.** The number of colleges and schools at Cornell
> - **C.** The year the first class matriculated
> - **D.** The count of bells in the original chimes set
> - **E.** The steps down Libe Slope from Uris to West Avenue

<details>
<summary>🔍 Click to reveal answer</summary>

**A** — There are 161 steps up McGraw Tower; the list’s number is a wink to that climb.

</details>

## Quiz Topics Covered

- 🏛️ Campus traditions & rituals
- 📜 University history & founding stories
- 🌟 Famous alumni & their connections
- 🗺️ Hidden spots & insider knowledge
- 🎯 Little-known facts & surprising trivia

---

<div align="center">

*Generated with 💜 by [Papersaurus](https://github.com/farmrecipes67) 🦕*

*Quiz content created using AI • Campus image generated with AI*

</div>

<!-- Open Graph Tags for Social Sharing -->
<!-- og:title: Cornell Insider Quiz -->
<!-- og:description: Think you know Cornell? Take this 10-question insider quiz covering campus traditions, history, famous alumni, and little-known facts! -->
<!-- og:image: https://drive.google.com/uc?export=view&id=1puPP51NDRau0qOjzJG3QUyjF4cEvmIyE -->
<!-- og:type: website -->
