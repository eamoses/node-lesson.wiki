# YouTube Video Notes

Focusing on the Process object in node, we'll go over what `stdin` and `stdout` do.

`STDIN`: Standard Input

`STDOUT`: Standart Output

These two objects serve as a way to communicate with a process while it is running.

## 1. Using them to read and write data to the terminal
We've been using `stdin` and `stdout`: The console.log actually uses it to both log the message and add in a line-space to write to the terminal!

Standard process syntax:
`process.stdout`
Use the `.write()` method to write strings to the terminal (similar to console.log!)

ADD TO `ask.js` file:
`process.stdout.write("Hello ");` // notice the space after the "o"
`process.stdout.write("World! \n\n\n\n");`

THEN:
```javascript
// We will ask the questions from an array named `questions`
var questions = [
    "What is your name?"
    "What is your favorite hobby?"
    "What is your preferred programming language?"
];
// Then, we will save the answers to another array called `answers`
var answers = [];
// Our function will actually ask questions from our `questions` array using `stdout`
function ask(i){
    process.stdout.write(`\n\n\n\n ${questions[i]}`);
    process.stdout.write("  >  ");
};
// Call the function by asking one question at a time
ask(0)
```

## 2. Using them to communicate with a child process

```javascript
// NOTE: If you run this in terminal, you'll notice that our command line prompt prints out after the question. This is where we can introduce and use the `listener`
// Change `ask.js` in this way:
process.stdin.on('data', function(data){
    // When the `ask()` function is called, this callback function will fire and 
    process.stdout.write('\n', + data.toString().trim() + '\n');
});
```

Now, when we run the above code in our `ask.js` file, the process doesn't stop. It continues running because we're using Nodejs asynchronously. Since we're waiting for some input, it'll be handled with the asynchronous callback in our `.on()` method call.

Nodejs is using `stdin` process when we answer the question within the terminal.

To stop the application, we have to hit `control`+`c`

### Saving to Answers Array

Now we can change the code within the child process `.on()` data callback to save the answers to our questions to the `answers` array.

```javascript
process.stdin.on('data', function(data){
    
    answers.push(data.toString().trim());
    
    if (answers.length < questions.length){
        ask(answers.length);
    } else {
        process.exit();
    }

});
```

* Run the above code and show how it just exits the process

Before exiting the process, we'd like to write out our answers to our user.

```javascript
process.on('exit', function(){
    process.stdout.write("\n\n\n");
    process.stdout.write(`Go ${answers[1]} ${answers[0]}, you can finish writing ${answers[2]} later.`
    process.stdout.write("\n\n\n"); 
}
```