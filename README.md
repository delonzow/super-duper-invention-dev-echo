# Worm Simulator deployed through GCP (super-duper-invention-dev-echo) 
> fun game where you fight to survive!

## authorship
- [Delonzo Weaver](https://github.com/delonzow), November 30th 2026, Version 1.0
- Production App: [https://delo.barrycumbie.com/](https://delo.barrycumbie.com/)
- GCP IP Address: 35.222.6.33
- GitHub repository: [https://github.com/delonzow/super-duper-invention-dev-echo](https://github.com/delonzow/super-duper-invention-dev-echo)

## SSH Access Verification

I successfully connected to my GCP VM from my
local Windows computer using an ED25519 SSH key.

My public key was configured through GCP VM metadata.

- [SSH Verification Issue](https://github.com/delonzow/super-duper-invention-dev-echo/issues/1))

## user story 
- **as a gamer**
- **i want to play a difficult game**
- **so that life isnt as boring and I can feel better about myself for beating a challenging game!** 

## narrative

> You are the worm.
> In this game world, life is cruel, and every day is a struggle to survive. Thankfully it has a gamer like YOU to control it. Without you guiding it, it would've perished a long time ago... Help the worm survive!

## about the app

###

### wireframe & game ideas

- [wiki/wireframe](https://github.com/delonzow/urban-umbrella-dev-charlie/wiki/Wireframe)
- [issue/game idea](https://github.com/delonzow/urban-umbrella-dev-charlie/issues/1)


### project directory structure

```test
urban-umbrella-dev-charlie-main/
├───index.html
├───README.md
├───assets/
│   ├───scripts/
│   │       ├───full-game-script.js
│   │       └───game-script.js
│   │       
│   └───styles/
│           ├───full-game-styles.css
│           └───styles.css
└───pages/
        full-game.html
```

### tech stack
- HTML5
- CSS
- JavaScript
- Google Fonts
- Bootstrap

### code snippet

- this code allows the user to reset the game when pressing a button 

```js
$("#resetBtn").click(function () {
  score = 0;
  health = 3;
  gameRunning = false;

  $("#score").text(score);
  $("#health").text(health);

  $("#worm").css({
    left: "50px",
    top: "50px",
  });
});

```


### my future ideas!
> check out Sprint 99 for future app ideas!

- [my milestone/sprint 99](https://github.com/delonzow/urban-umbrella-dev-charlie/milestone/1)
