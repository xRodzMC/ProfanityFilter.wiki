# Introduction
Welcome to Plugin Wiki, Here's the basic of sequence in structure of Plugin API. It's introduce the speech of the chat block them.

# Why you should use this one?
It is easy to find out more with profanities. Make sure you have listed of profanities want you to block.

# Simple Configuring
Make sure you have list of profanities that will be use.
```php
$words = ["your-word","another-word"];
```
Or simplify it on your config.
```php
$words = $this->getConfig()->get("profanity-words");
```
Your config must be formatted like this:
```yml
profanity-words:
   - "your-word"
   - "another-word"
```
Make sure its in `array` otherwise cause of error's.

# Simple Detecting
This how's formatted to use the function.
```php
PluginAPI::detectProfanity(string $message, array $words)
```

Now `$words` can be [defined here](#simple-configuring)

You can now execute these plugin api by using this method:

```php
use pocketmine\event\Listener;
use pocketmine\event\player\PlayerChatEvent;
use xqwtxon\ProfanityFilter\PluginAPI;

class Example implements Listener {
     public function onChat(PlayerChatEvent $ev): void {
     $player = $ev->getPlayer();
     $message = $ev->getMessage();
     $words = ["your-word","another-word"];
     if(PluginAPI::detectProfanity($message, $words)){
         $ev->cancel();
         $player->sendMessage("Watch your language!");
     }
}
```

This is one of my examples which working as of now.