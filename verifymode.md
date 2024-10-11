В версии [115.0.5790.114](https://github.com/deemru/Chromium-Gost/releases/tag/115.0.5790.114) добавлена опция командной строки `verifymode` по управлению режимами проверки сертификатов:

```
• 3 - синхронно verify( offline ) + при необходимости в потоке verify( online ) (по умолчанию)
• 2 - в потоке verify( online )
• 1 - синхронно verify( online )
```

Например: `chrome --verifymode=1`