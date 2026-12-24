# pc-wake

Сюда Claude кладёт команду для ПК, а бот на телефоне раз в 3 секунды её проверяет.

Включить (действует 10 минут):

```
date +%s > wake.txt && git commit -am "wake" && git push
```

Выключить (действует 3 минуты; ПК выключается принудительно, несохранённое пропадёт, поэтому только по прямой просьбе владельца):

```
echo "$(date +%s) off" > wake.txt && git commit -am "off" && git push
```

Запустить CS2 (действует 10 минут; если ПК выключен, он сначала включится):

```
echo "$(date +%s) cs2" > wake.txt && git commit -am "cs2" && git push
```

Включить телевизор (действует 10 минут; телевизор один раз выбирается в боте командой `/tv`):

```
echo "$(date +%s) tv" > wake.txt && git commit -am "tv" && git push
```

Выключить телевизор (действует 3 минуты; бот должен быть один раз привязан командой `/tv_pair`):

```
echo "$(date +%s) tvoff" > wake.txt && git commit -am "tvoff" && git push
```

Открыть на телевизоре фильм или видео (действует 3 минуты; если телевизор выключен, он сначала включится). Только ссылки https на Netflix и YouTube: сначала найти точную ссылку вида `https://www.netflix.com/title/ID` или `https://www.youtube.com/watch?v=ID`:

```
echo "$(date +%s) tvopen ССЫЛКА" > wake.txt && git commit -am "tvopen" && git push
```

Нажать кнопки пульта телевизора (действует 3 минуты; только на включённом, до 20 кнопок через запятую): home, back, up, down, left, right, ok, volup, voldown, mute, playpause, play, pause, stop, next, prev, rewind, forward. Закрыть ролик — `back`.

```
echo "$(date +%s) tvkey down,down,ok" > wake.txt && git commit -am "tvkey" && git push
```

Режим стримера (действует 10 минут; если ПК выключен, он сначала включится): Firefox с Nekto.me, Twitch, DonationAlerts и VK, OBS, TikTok LIVE Studio. Эфир сам не начинается.

```
echo "$(date +%s) stream" > wake.txt && git commit -am "stream" && git push
```

Состав режимов лежит на ПК в `tg\pcbot\modes.json`, новые режимы запускаются так же, по имени.
