В версии [94.0.4606.54](https://github.com/deemru/Chromium-Gost/releases/tag/94.0.4606.54) добавлена опция командной строки `ciphers`, которая отвечает за набор сюит при работе TLS ГОСТ.

Например `--ciphers="C102:FF85"` задействует только 2 сюиты в наборе `C102` и `FF85`.

Набор сюит по умолчанию: https://github.com/deemru/Chromium-Gost/blob/e406d9f63fb42030e4b39cad7bd520fc5ac0db81/src/gostssl.cpp#L659-L665
