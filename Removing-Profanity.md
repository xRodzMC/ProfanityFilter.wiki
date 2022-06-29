### Remove Profanity Languages
Well, you can now remove profanity message and replace it like **** characters. Simplify of it.
```php
PluginAPI::removeProfanity(string $message, array $words);
```

### How it works?
```php
public function onChat(PlayerChatEvent $ev) :void {
    $message = $ev->getMessage();
    $words = ["your-word", "another-word"];
    if(PluginAPI::detectProfanity($message, $words)){
        $ev->setMessage(PluginAPI::removeProfanity($message, $words)); // example: your-word as ********* characters.
     }
}
```
So, it will removes the profanity words and replace them `*` characters as blocking them.