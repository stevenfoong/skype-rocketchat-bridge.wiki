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

## How it work ?

This is an overview how it work.

### Skype to Rocket.Chat

It rely on SkPy to retrieve message from the group chat. The skype bot account in the group chat wouldn't send the message detail to the webhook endpoint unless it's name was mention or the message to all.

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat.png)

Each group chat that need to bridge the message will need to include the skype account that use by SkPy and the Azure bot. Any new message send to the group chat, SkPy will capture and process it then send it to RocketChat using Webhook configure at RocketChat.

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat-Attachment.png)

For message that has attachment, the script will upload the attachment into Rocketchat using API interface. (I cant figure out how to upload attachment in Rocketchat webhook. If anyone know how, please guide me.)

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/SkypeToRocketChat-VoiceMessage.png)

For voice message, the script will base on the URL link in the message, download the audio clip from the Skype API and upload to Rocketchat using API.

### Rocket.Chat to Skype

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/RocketChatToSkype.png)

When there is new message in the selected group chat, Rocketchat webhook capture the message and send it to the python script. Then the script will pass the message to skype using Azure bot API interface base the channel mapping configuration.

![](https://github.com/stevenfoong/skype-rocketchat-bridge/raw/master/RocketChatToSkype-Attachment.png)

For message that has attachment, the script will download the attachment from Rocketchat using API interface and send it to skype using Azure bot API.

## Why we build it ?

