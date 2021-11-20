## Line Bot Designer
- With Line Bot Designer, you can easily design the front-end message template without coding

- You can download it from here: https://developers.line.biz/en/services/bot-designer/

![](https://i.imgur.com/ECkzDAa.png)


## Using Line Bot Designer
- try it yourself :)


## Import the message template to our bot
- Copy the JSON string on the bottom right

![](https://i.imgur.com/4k5TpfQ.png)

- In our project, navigate to the folder `responses`, create a file called `test.json`

- Paste the JSON string you copied into that file

![](https://i.imgur.com/g92On8W.png)


## Apply change to Heroku
- Each time you edit the project, you need to deploy it in order to see the change take effects
- Deploy commands are
```
git add -A 
git commit -m "DESCRIBE WHAT DID YOU DO SINCE LAST CHANGE HERE"
git push heroku
```

## See the effect
- After deployed, type random text to trigger the welcome message
- then, type the file name you created (in this case, `test`), you can see the result


<img src="https://i.imgur.com/vsxRX1U.png" width="30%">
