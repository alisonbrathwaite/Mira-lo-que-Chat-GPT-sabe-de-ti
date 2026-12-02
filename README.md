# Link Awareness Project

A harmless project built out of curiosity to see how fast a believable sentence beats good judgment. Friends received a link with the message "they just leaked what ChatGPT knows about you." Behind it, a page pretends to install a virus, then reveals the prank and shares four quick tips for spotting suspicious links.

**Result: 46 people opened it in 4 hours.**

## Try it yourself

Curious about what my friends saw? It is only a prank and completely harmless. Nothing is installed and no personal data is collected.

[Open the live project](https://alisonbrathwaite.github.io/Mira-lo-que-Chat-GPT-sabe-de-ti/)

The counter is anonymous and keeps growing with every visitor, so the number you see may be higher than the original result.

## What it does

1. The visitor opens the link and sees a fake installation with a progress bar and alarming status messages.
2. At 100 percent the page admits the prank and asks what they would have done if it had been real.
3. It shows four quick tips for spotting suspicious links and tells the visitor which number of victim they were.

Nothing is installed and no personal data is collected. The only thing stored is one anonymous number.

## Screenshots

### The fake installation
![Fake installation](images/01-fake-install.png)

### The reveal
![Reveal screen](images/02-reveal.png)

### How the message was sent
![Chat message](images/07-chat-message.jpeg)

## How it works

The page is plain HTML, CSS and JavaScript hosted on GitHub Pages. A Firebase Realtime Database stores a single counter called `victims`. The first time a browser opens the page, it adds one to the counter and saves its number locally, so each person is counted only once.

### The counter

![Firebase counter](images/03-firebase-count.png)

### Security rules

The rules only accept a new value that is exactly one higher than the current one, so the counter cannot be reset or inflated from the browser.

```json
{
  "rules": {
    "victims": {
      ".read": true,
      ".write": "newData.isNumber() && newData.val() == data.val() + 1"
    }
  }
}
```

![Firebase rules](images/04-firebase-rules.png)

### Deployment

The project is published with GitHub Pages from the main branch.

![GitHub Pages](images/05-github-pages.png)

![Repository structure](images/06-repo-structure.png)

## Built with

- HTML, CSS and JavaScript
- Firebase Realtime Database
- GitHub Pages

## Lessons learned

- My first repository name gave the joke away before anyone clicked, so I renamed it.
- At one point I thought the counter was resetting. My own test visits were the ones skewing the numbers.
- No exploit and no malware were needed, only curiosity and a believable sentence.
- A prank that ends in a conversation teaches more than any warning email.

## Privacy and purpose

This project is for awareness only. It does not collect names, addresses, cookies, device information or any personal data, and it does not install or download anything. Visitors are told right away that it was a prank.

## Tips shown to visitors

- Check who sent a link before you click.
- Hover over the link and read the real address.
- If it feels urgent or too good to be true, it is probably a trap.
- When in doubt, ask the sender through another channel.
