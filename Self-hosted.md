# Self-hosted
There are a few different ways to begin using the bot, depending on your preferences


## Easy Deploy
Use one of those free hosting providers

### A. [Heroku]()
*Note: Requires a (free) Heroku account*

Provides:
  - Free deployment of app
  - Downtime after periods of inactivity

### B. [Repl.it]()
*Note: Requires a (free) Replit account*

Provides:
- Free deployment of app
- Downtime after periods of inactivity ([solution 1](https://repl.it/talk/ask/use-this-pingmat1replco-just-enter/28821/101298), [solution 2](https://repl.it/talk/learn/How-to-use-and-setup-UptimeRobot/9003))


## Manual

##### Requirements
- NodeJS v16.9 or newer
- Git
- Redis


#### Steps

1. Clone the repo
```bash 
$ git clone https://github.com/abdulrahman1s/Gabriel-bot.git
$ cd Gabriel-bot
```

2. Create a file named `.env` and put the following
```
DISCORD_TOKEN=your-discord-token-here
REDIS_URI=redis-database-url
```

3. Install the required packages and run
```bash
$ npm run build && npm run start
```


