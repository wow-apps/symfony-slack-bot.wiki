## Create message

```php
use WowApps\SlackBotBundle\DTO\SlackMessage;
use WowApps\SlackBotBundle\Service\SlackBot;
```

### Fill DTO:

#### Simple message

```php
$slackMessage = new SlackMessage();

$slackMessage
    ->setIcon('http://cdn.wow-apps.pro/slackbot/slack-bot-icon-48.png')
    ->setText('If you read this - SlackBot is working!')
    ->setRecipient('general')
    ->setSender('WoW-Apps')
;
```

#### Message with quote

```php
$slackMessage = new SlackMessage();

$slackMessage
    ->setIcon('http://cdn.wow-apps.pro/slackbot/slack-bot-icon-48.png')
    ->setText('If you read this - SlackBot is working!')
    ->setRecipient('general')
    ->setSender('WoW-Apps')
    ->setShowQuote(true)
    ->setQuoteType(SlackBot::QUOTE_SUCCESS)
    ->setQuoteText('Some text inside quote')
    ->setQuoteTitle('SlackBot for Symfony 3')
    ->setQuoteTitleLink('https://github.com/wow-apps/symfony-slack-bot')
;
```

| Method | Required | @var | @return | Description |
|---|:---:|:---:|:---:|---|
| setIcon | - | string |  | Set url of custom icon for Bot in Slack. Accept _*.jpg_, _*.png_ with size 48x48 px. If not set, will get from options |
|   | ✔ |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |