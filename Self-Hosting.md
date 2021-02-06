## How do I run my own instance of the bot?

First, create a new bot user by heading over to https://discord.com/developers/ and signing in with your Discord account. Create a new application, give it a name, and then click on "Bot" on the left side of the panel.

![Discord Developer Applications Portal](https://i.imgur.com/x1l0PRj.png)
![Discord Developer new Application](https://i.imgur.com/eOuNucx.png)

Then, give the bot a name and click the "copy" button under Token. This is your API token, and will be used later in the bot configuration. **Never reveal your API token to anyone!**

![Discord Developer Bot Application](https://i.imgur.com/hVfmCLH.png)

# Docker configuration (recommended)
Coming soon
​
# .jar configuration

Download the latest artifact from [the releases page](https://github.com/thetechnicalfox/baristabot/releases) and move it into a new folder

Create a new file `.env.local` in that directory. Copy the contents from [the sample file](https://github.com/thetechnicalfox/baristabot/blob/main/.env.local.sample) in the GitHub repository and paste them into this new file

Fill in the required fields. Example:

| Key | Value  |
| :---:   | :-: |
| BOT_TOKEN | AbcGjbF_1234gBioPlbAquGmb5-gPOmbq0tFjgQmbtiAmxz-wpyi68BmatI |
| BOT_PREFIX | b. |
| BOT_ELEVATED | 581245912691782591 |

Save the env configuration file.

In the bot directory, run the command `java -jar {jar-name}.jar`