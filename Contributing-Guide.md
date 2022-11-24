<div align="center">
    <h1>Contributing guide</h1>
    <p> So you want to contribute to Status Checker? Well firstly, thank you for your consideration, please ensure that you read all of this. If you have any questions or need help, please join the <a href="https://discord.gg/2w5KSXjhGe"> Discord server</a> and ask in our support forums.</p>
</div>

<br>

<div align="center">
    <h1> Are you in the right place? </h1>
    <p>First of all, let's make sure you're in the right place. If you're looking to report a bug or make a suggestion then that should be done in the <a href="https://github.com/wotanut/status/issues"> Issues tab.</a> If you're looking to ask a question or need help then that should be done in the <a href="https://discord.gg/2w5KSXjhGe"> Discord server.</a> If you're looking to contribute to the codebase then you're in the right place.</p>
</div>

<br>

<div align="center">
    <h1>Your first contribution</h1>
    <p> If you don't know where to begin, try looking through the <a href="https://github.com/wotanut/status/issues"> Issues tab.</a> Particularly those marked with the <code>Help wanted</code> tag. After you've selected which issue you would like to tackle or feature you want to create, please discuss your changes with the community in the <a href="https://discord.gg/2w5KSXjhGe"> Discord server.</a></p>
</div>

<br>

<div align="center">
    <h1>The Codebase</h1>
    <p> The codebase is broken down into two things, the app and the utilities. The app consists of helper.py and app.py which runs the app and provides utility functions that are directly useful to the app, such as firing a notification. The utilities are located in the utilities folder and are responsible for the database and other related data. The best way to learn about the app is to mess around with it.</p>
</div>

<br>

<div align="center">
    <h1>The Database</h1>
    <p> There are two tables in the Database, the applications table and the users table. The users table contains the following keys.</p>
    <br>
</div>

{

    "id" : "user ID <- randomly generated",
    "subscriptions" : {
        "application_id" : "the id of the application",
        "notification_id" : "the id of the notification"
    }
}



<div align="center">
   <p> Wheras the applications table contains the following keys</p>
</div>

{

    id : The applications unique ID. THIS IS NOT A BOT ID
    "type" : " either dbot, web or mc"
    url : " the url of the application" <- only applicable for MC and WEB
    bot_id : " the bot id of the application" <- only applicable for dbot
    name : " the name of the application"
    notifications : {
    Notification_ID : {
        
    },
}

<div align="center">
   <p> Where the Notification_ID is a uniquely generated ID which can contain any of the following</p>
</div>


{

    Notification_ID : {
        email : {
            address : "the email address to send to",
            content : "the content of the email"
        }
        sms : {
            number : "the number to send to",
            content : "the content of the sms"
        }
        discord_dm : {
            id : "the id of the user to send to",
            content : "the content of the dm"
        }
        discord_channel : {
            id : "the id of the channel to send to",
            content : "the content of the message"
            auto_publish : bool
            lock_server : bool
            pin : bool
        }
        webhook : {
            url : "the url of the webhook",
            payload : "the content of the webhook"
            content_type " usually application/json but can also be other types"
        }
    }

}

<div align="center">

   <p> The database can be a confusiong place, if you don't understand what you're doing with it, clone the app, run the bots configuration commands and then use <a href="https://marketplace.visualstudio.com/items?itemName=alexcvzz.vscode-sqlite"> This VSCode extension</a> to see into the database</p>
    
</div>


<br>

<div align="center">
    <h1>Pull Requests</h1>
    <p> Please follow these steps to have your contribution considered by the maintainers.</p>
    <ol>
    <li> Follow the Styleguides</li>
    <li> Ensure that your code is well documented AND tested</li>
    </ol>
</div>

<br>

<div align="center">
    <h1>Style Guidlines</h1>
    <p> Please follow these styleguidlines when contributing to the codebase</p>
    <h2> Git Commit Messages </h2>
    <p> Please follow the <a href="https://www.conventionalcommits.org/en/v1.0.0/"> Conventional Commits</a> standard when writing your commit messages. This makes it easier for the maintainers to understand what you've done.</p>
    <h2>Python Style Guides</h2>
    <p> This code follows the <a href="https://peps.python.org/pep-0008/"> pep8</a> guidelines, don't worry about reading it all, the TL;DR is to just look at the other parts of the repository and be consistent.</p>
</div>