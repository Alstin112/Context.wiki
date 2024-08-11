In the testers, exist some try-catchs to evit the game to crash.
For example:

```js
let n = 3;
print(n.isPositive());
```

the method `isPositive()` don't exist. Instead of crashing the game, the building only will display the error, equal in the console of the game.

![image](https://github.com/user-attachments/assets/4e9325cf-ce0c-43c4-a46f-f2e26aaa9064)
 
this occurs because the function that runs inside the game, runs inside the try-catch that is around the code.

```js
try{
   //Your code
} catch (e) {
   showError(e)
}
```

But in some cases, your code can avoid this try-catch. For example:

```js
let bd = new BaseDialog("@editmessage");
bd.addCloseButton();

let n = 3;
let btn = new TextButton("instant Crash");
btn.clicked(function(){
    n.isPositive()
});

bd.buttons.add(btn);
bd.show();
```
is this case you send the function with error out the try-catch and runs-it. Because of this, your game will crash.

To avoid this, you can write try{}catch{} inside all your functons.
```js
let bd = new BaseDialog("@editmessage");
bd.addCloseButton();

let n = 3;
let btn = new TextButton("instant Crash");
btn.clicked(function(){
    try{
        n.isPositive()
    }catch(e){
        print(e.message)
    }
});

bd.buttons.add(btn);
bd.show();
```
but if your code has like 20 arrow functions, this will look messy.

With this in mind, there is the function called **Safe Mode**, and this will automatcly adds try-catch in the hard way to all your function (Yes, they will hiddenly change you code), with the objective to never crash your game.

With this mode active you can safely write (almost) anything you want.