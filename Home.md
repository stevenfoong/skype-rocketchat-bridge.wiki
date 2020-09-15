# Welcome to the skype to Rocket.Chat bridge wiki!

## Features

### Skype -> Rocket.Chat

* Rich Text
* File attachment
* URL
* Quote message
* Quote Rich text
* Voice Message

### Rocket.Chat -> Skype

* Plain text message (no plan to support rich text due the Azure bot has limitation on supporting rich text.)
* File attachment (only media files and gif is supported. Bot at Azure not supported yet to send an attachments from bots such as PDF. A bots in Skype can send only media attachments (video, audio) due to security concerns with sending potentially dangerous files. In future when I have time , i might change the attachment using SkPy library.)
* URL

## Installation

### Register a bot service at Azure.

Please base on [official guide](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-quickstart-registration) to register a bot channel at azure.

In the registration process, you will receive an Application ID and client secret. This is the value for environment variable `SKYPE_BOT_ID` and `SKYPE_BOT_SECRET`.

### Create a bot account in RocketChat.

Please base on [official guide](https://docs.rocket.chat/guides/bots/create-and-run-a-bot) to create a bot account in RocketChat.

Log in RocketChat using the newly create bot account then follow this [guide](https://martinschoeler.github.io/docs-1/developer-guides/rest-api/personal-access-tokens/) to create personal access token. This is the value for environment variable `ROCKETCHAT_X_Auth_Token` and `ROCKETCHAT_X_User_Id`.

### Configure webhooks in rocket chat.

You will need to configure 1 incoming WebHook and 2 outgoing WebHook. You can follow this [guide](https://docs.rocket.chat/guides/administrator-guides/integrations) to configure WebHook.

First incoming WebHook is for RocketBridge.py to send message. You can name it Message from skype. Here is the script.

```
class Script {
  process_incoming_request({ request }) {
    var content = request.content;

    var message_icon = ":chipmunk:";
    var attachments = [{}];
    var text = '';
    var username = "skype";
    var channel = '';

    if(content.event){
      username = content.event;
    }
    
    if(content.emoji){
      message_icon = content.emoji;
    }

    if(content.attachment)
    {
      for(var key in content.attachment){
        attachments[0][key] = content.attachment[key];
      }
    }

    if(content.channel){
      channel = content.channel;
    } else {
      channel = "debug-channel";
    }
    
    if(content.from.name){
      username = content.from.name;
    } else {
      username = content.from.id;
    }
    
    if(content.avatar){
      icon_url = content.avatar;
    } else {
      icon_url = "https://vignette.wikia.nocookie.net/logopedia/images/f/fb/Skype_Logo_2019.svg/revision/latest/scale-to-width-down/340?cb=20191207211056";
    }
    
    if(content.conversation){
      //text = content.text + "*" + content.conversation.id;
      text = content.text;
    } else {
      text = content.text;
    }
    
    
    // channel = content.channel;

    // background debug
    console.log(content);

    return {
      content: {
        username: username,
        //icon_emoji: message_icon,
        icon_url: icon_url,
        text: text,
        channel: channel,
        attachments: attachments
      }
    };
  }
}
```
After you create this incoming WebHook, you will find the WebHook URL in the configuration page. This is the value for environment variable `ROCKETCHAT_URL`.

Secondly is to create an Outgoing Webhook, Message Sent will trigger the event.

This is the script.

```
class Script {
        prepare_outgoing_request({ request }) {
          console.log(request.data);
            if (request.data.bot) {
                //Don't repost messages from the bot.
                return { };
            } else if (request.data.user_name == "skype.bot") {
                //Don't repost messages from the bot.
                return { };
            } else {
                return {
                    url: request.url,
                    method: 'POST',
                    headers: {"ContentType":"application/json","Content-type":"application/json"},
                    data : request.data,  
                };
            }
        }
    }
```

Lastly is to create an Outgoing Webhook trigger when File Uploaded.

Here is the script.
```
class Script {
        prepare_outgoing_request({ request }) {
          console.log(request.data);
            if (request.data.bot) {
                //Don't repost messages from the bot.
                return { };
            } else if (request.data.user_name == "skype.bot") {
                //Don't repost messages from the bot.
                return { };
            } else {
                return {
                    url: request.url,
                    method: 'POST',
                    headers: {"ContentType":"application/json","Content-type":"application/json"},
                    data : request.data,  
                };
            }
        }
    }
```

Once you have all the environment parameter, you are ready to launch the container.

But before you launch the container, remember to create a file name `channel.py` under folder `/data/skype-rocketchat-bridge`.

The content of the file will be something like this.

```
channel_id = {
  'channel-ID-InRocketChat-1':'Channel-ID-InSkype1',
  'channel-ID-InRocketChat-2':'Channel-ID-InSkype2',
  'channel-ID-InRocketChat-3':'Channel-ID-InSkype3'
}
```
Otherwise the message from RocketChat wouldn't be able to send Skype.

## How it work ?

This is an overview how it work.

### Skype to Rocket.Chat

It rely on SkPy to retrieve message from the group chat. The skype bot account in the group chat wouldn't send the message detail to the webhook endpoint unless it's name was mention or the message to all.

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat.png)

Each group chat that need to bridge the message will need to include the skype account that use by SkPy and the Azure bot. Any new message send to the group chat, SkPy will capture and process it then send it to RocketChat using Webhook configure at RocketChat. The group chat name from the Skype must be exist in the RocketChat, otherwise the message will be discard.

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat-Attachment.png)

For message that has attachment, the script will upload the attachment into Rocketchat using API interface. (I cant figure out how to upload attachment in Rocketchat webhook. If anyone know how, please guide me.)

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat-VoiceMessage.png)

For voice message, the script will base on the URL link in the message, download the audio clip from the Skype API and upload to Rocketchat using API.

### Rocket.Chat to Skype

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/RocketChatToSkype.png)

When there is new message in the selected group chat, Rocketchat webhook capture the message and send it to the python script. Then the script will pass the message to skype using Azure bot API interface base the channel mapping configuration. The script will forward the message base on the mapping in [channel.py](https://github.com/stevenfoong/skype-rocketchat-bridge/blob/master/channel.py).

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/RocketChatToSkype-Attachment.png)

For message that has attachment, the script will download the attachment from Rocketchat using API interface and send it to skype using Azure bot API.

## Why we build it ?

Currently we are using free version of skype to communicate with customer. We have difficulty to manage the team member account in the group chat. The customer service personal either using their personal account or register a new account to join the group chat. When they resign or join another team, we will have to remove the team member from the group chat manually.

By developing this bridge, all the customer service personal join the group chat in RocketChat (which manage by us with ldap authentication) and they will be able to communicate with the client who join the group chat in Skype. The Skype account which join the group will be manage by the customer service team lead and manager. Only one or two accounts need to hand over when the team lead or manager is changing.

## Things need to be done

* Handle message send from bot
* Script to find the channel id in skype