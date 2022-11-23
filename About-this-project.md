<div align="center">
    <h1>About this project</h1>
    <p>Status checker is an open source utility tool concepted and maintained by <a href="https://github.com/wotanut">Sambot</a> designed to alert the user when their application becomes unresponsive. It all started in 2021 when <a href="https://www.bleepingcomputer.com/news/technology/ovh-data-center-burns-down-knocking-major-sites-offline/"> an OVH data centre burnt down</a> knocking thousands of bots, websites, applications and other vital code infastructure offline. In response to this, I decided to start an open source project that could notify a user the minute their application become unresponsive. Within 4 months of the incident the first private version of Status Checker was made and monitoring my discord bot at the time Cache, now after numerous rewrites it is available to the public, open source and can track more than just discord bots.</p>
</div>

<br>

<div align="center">
    <h1>How does Status Checker work?</h1>
    <p>Status Checker splits everything into two, Discord bots and eveyrthing else, this is becuase thanks to Discord's API we can recieve bots going down instantly, for everything else (Minecraft servers, websites etc..) Every 5 minutes a requset is made to the url and if the HTTP response is not 200 then Status Checker sends the notification. Each bot or website is called an application or a service and each notification, rather obviously, is called a notification.</p>
<div>

<br>

<div align="center">
    <h1>Wiki</h1>
    <p>You can find all sorts of helpful guides in this wiki, including how to contribute, how to self host and how to setup Status Checker for your application, however if you are ever in need of any help don't hesitate to join the <a href="https://discord.gg/2w5KSXjhGe"> Discord server</a> and ask in our support forums.</p>
<div>

<br>
