Examble in discord bot
```js
const Discord = require("discord.js"), client = new Discord.Client();
//Loading the btxt-module
const chars = require("btxt-module");
//Whenever a message was sent on the guilds thats the bot hold, also dm
client.on('message', message => {
//Ignore bots messages
if (message.author.bot) return;
//Command prefix
if (message.content.substring(0, 1) == '!') {
        var args = message.content.substring(1).split(' '), cmd = args[0];
        args = args.splice(1);      
switch(cmd) {         
 case 'btxt':
//lets say someone sent "!btxt Hello World". arg_btxt is gonna be "whats chars.btxt("Hello World") return"
 var arg_btxt = chars.btxt(message.content.substring(6));
 message.channel.send(`**${message.author.username}** - ${arg_btxt}`);
break;
}}
});
```