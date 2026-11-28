# Qore

```python
import math
import os
import signal
import time
from qore import Qore, LocalStatus, is_fatal_status, status_name

stop = False
signal.signal(signal.SIGINT, lambda *_: globals().update(stop=True))

client = Qore("dat/items.dat", debug=True)
log = client.log()
manager = client.bot_manager()
bot = manager.add_bot("bot-1")

bot.set_game_version("5.62")
bot.set_game_protocol("232")
bot.set_login_method("ltoken")
bot.set_ltoken(os.environ.get("LTOKEN", ""))

def on_variant(vlist):
    if vlist.get(0) == "OnConsoleMessage":
        log.info(f"[Console] {Qore.remove_color(str(vlist.get(1) or ''))}")

bot.add_callback("OnVariantList", "console", on_variant)

try:
    if not bot.connect():
        raise RuntimeError("connect gagal")

    while not stop and bot.get_status()["local"] != LocalStatus.Online:
        cur = bot.get_status()["local"]
        if is_fatal_status(cur):
            raise RuntimeError(f"fatal login: {status_name(cur)}")
        time.sleep(1)

    target = "START"
    while not stop and (not bot.is_in_world() or bot.get_world().name.upper() != target):
        bot.join(target)
        time.sleep(5)

    while not stop and bot.is_in_world():
        for obj in bot.get_world().get_objects():
            if obj["id"] != 242:
                continue
            tx, ty = math.floor(obj["pos"]["x"] / 32), math.floor(obj["pos"]["y"] / 32)
            if bot.find_path(tx, ty):
                bot.collect(242, tx, ty)
        time.sleep(3)
finally:
    bot.disconnect()
    manager.remove_bot(bot.id)
    client.shutdown()
```
