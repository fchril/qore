# Qore

#### `Qore(items_dat_path: str, debug: bool = True)`
Inisialisasi client dan memuat `items.dat`.
```python
client = Qore("dat/items.dat", debug=True)
```

#### `client.bot_manager() -> BotManager`
Mengambil instance `BotManager`.
```python
manager = client.bot_manager()
```

#### `client.get_item_info(item_id: int) -> dict`
Mengambil metadata item dari `items.dat`.
```python
wl = client.get_item_info(242)
print(wl["name"], wl["rarity"])
```

#### `client.log() -> Logger`
Mengambil logger bawaan (`debug`, `info`, `warn`, `error`).
```python
log = client.log()
log.info("Bot dimulai")
log.error("Gagal login")
```

#### `client.get_version() -> str`
Mengembalikan versi library `qore`.
```python
print(client.get_version())
```

#### `client.shutdown() -> None`
Mematikan seluruh bot dan membersihkan resource.
```python
client.shutdown()
```

#### `Qore.remove_color(text: str) -> str`
Menghapus kode warna Growtopia dari teks.
```python
clean = Qore.remove_color("`2Hello `oWorld!")  # "Hello World!"
```

#### `Qore.sleep(ms: int) -> None`
Sleep blocking dalam milidetik.
```python
Qore.sleep(1000)
```

---

### 3. Class `BotManager`

#### `manager.add_bot(id: str) -> Bot`
Membuat bot baru dengan ID unik.
```python
bot = manager.add_bot("bot-1")
```

#### `manager.get_bot(id: str) -> Optional[Bot]`
Mengambil bot berdasarkan ID, atau `None` jika tidak ada.
```python
bot = manager.get_bot("bot-1")
```

#### `manager.get_bots() -> list[Bot]`
Mengembalikan daftar seluruh bot.
```python
for b in manager.get_bots():
    print(b.id)
```

#### `manager.remove_bot(id: str) -> None`
Menghapus bot dari manager.
```python
manager.remove_bot("bot-1")
```

---

### 4. Class `Bot`

#### Identitas, Status & Spoofing

- **`bot.id -> str`** — ID bot.
  ```python
  print(bot.id)
  ```
- **`bot.get_status() -> dict`** — Mengembalikan `{"local": int, "enet": int, "http": int}`.
  ```python
  if bot.get_status()["local"] == LocalStatus.Online:
      print("Online!")
  ```
- **`bot.get_captcha_url() -> str`** — Mengambil URL captcha jika diminta.
  ```python
  print(bot.get_captcha_url())
  ```
- **`bot.is_in_world() -> bool`** — Mengecek apakah bot sedang berada di world.
  ```python
  if bot.is_in_world():
      print(bot.get_world().name)
  ```
- **`bot.re_spoof() -> None`** — Mengacak ulang identitas device.
  ```python
  bot.re_spoof()
  ```

#### Login & Konfigurasi Auth

- **`bot.set_game_version(version: str)`** / **`bot.set_game_protocol(protocol: str)`**
  ```python
  bot.set_game_version("5.62")
  bot.set_game_protocol("232")
  ```
- **`bot.set_login_method(method: str)`** / **`bot.get_login_method() -> str`**
  ```python
  bot.set_login_method("ltoken")
  ```
- **`bot.set_login(growid_or_guest: str, password: Optional[str] = None)`**
  ```python
  bot.set_login("MyGrowID", "MyPassword")
  ```
- **`bot.set_ltoken(ltoken: str)`** / **`bot.get_ltoken() -> str`**
  ```python
  bot.set_ltoken("eyJ...")
  ```
- **`bot.set_mac(mac: str)`** / **`bot.set_rid(rid: str)`**
  ```python
  bot.set_mac("02:11:22:33:44:55")
  bot.set_rid("0123456789ABCDEF0123456789ABCDEF")
  ```
- **`bot.get_login_data() -> dict`** / **`bot.perform_auth() -> bool`**
  ```python
  if not bot.perform_auth():
      print("Auth gagal")
  ```

#### Koneksi & Proxy

- **`bot.connect(*args) -> bool`** / **`bot.reconnect() -> bool`** / **`bot.disconnect() -> None`**
  ```python
  if not bot.connect():
      print("Connect gagal")
  ```
- **`bot.set_enet_proxy(proxy: str)`** / **`bot.set_http_proxy(proxy: str, type: str = "http")`**
  ```python
  bot.set_http_proxy("user:pass@1.2.3.4:8080", "http")
  bot.set_enet_proxy("1.2.3.4:1080")
  ```
- **`bot.get_proxy(type: int) -> Optional[dict]`** / **`bot.remove_proxy(type: int)`**
  ```python
  proxy_info = bot.get_proxy(0)  # 0 = HTTP, 1 = SOCKS
  bot.remove_proxy(0)
  ```

#### Aksi World & Movement

- **`bot.join(world_name: str)`**
  ```python
  bot.join("START")
  ```
- **`bot.move(off_x: int, off_y: int)`** / **`bot.find_path(x: int, y: int) -> bool`**
  ```python
  if bot.find_path(25, 30):
      print("Sampai di tile!")
  ```
- **`bot.follow(netid: int)`** / **`bot.unfollow()`**
  ```python
  bot.follow(12)
  bot.unfollow()
  ```
- **`bot.place(item_id: int, off_x: int, off_y: int)`** / **`bot.punch(off_x: int, off_y: int)`**
  ```python
  bot.place(2, 1, 1)
  bot.punch(0, -1)
  ```
- **`bot.collect(*args: int)`**
  ```python
  bot.collect()             # semua di sekitar
  bot.collect(242, 1, 1)  # item tertentu di offset (1, 1)
  ```
- **`bot.drop(item_id, count=None)`** / **`bot.trash(item_id, count=None)`** / **`bot.f_drop(...)`** / **`bot.f_trash(...)`**
  ```python
  bot.drop(242, 5)
  bot.trash(2, 10)
  ```

#### Packet & State

- **`bot.send_packet(type: int, packet: str)`**
  ```python
  bot.send_packet(3, "action|quit_to_exit")
  ```
- **`bot.send_packet_raw(packet: dict)`**
  ```python
  bot.send_packet_raw({"type": 3, "value": 18, "punch": {"x": 25, "y": 30}})
  ```
- **`bot.get_local() -> dict`** / **`bot.get_world() -> World`** / **`bot.get_inventory() -> Inventory`**
  ```python
  me = bot.get_local()
  world = bot.get_world()
  inv = bot.get_inventory()
  ```

#### Callback (Thread-Safe / GIL)

- **`bot.add_callback(event_name: str, hook_name: str, callback)`**
  ```python
  def on_var(vlist):
      if vlist.get(0) == "OnConsoleMessage":
          print(Qore.remove_color(str(vlist.get(1) or "")))

  bot.add_callback("OnVariantList", "console", on_var)
  ```
- **`bot.remove_callback(hook_name: str)`** / **`bot.remove_callbacks()`**
  ```python
  bot.remove_callback("console")
  ```

---

### 5. `World`, `Inventory` & Helper

- **`world.name` / `world.get_tile(x, y)` / `world.get_tiles()` / `world.get_object(oid)` / `world.get_objects()` / `world.get_players()`**
  ```python
  for obj in bot.get_world().get_objects():
      print(obj["id"], obj["pos"])
  ```
- **`inv.slots_total` / `inv.slots_avail` / `inv.get_amount(item_id)` / `inv.get_items()`**
  ```python
  print("WL:", bot.get_inventory().get_amount(242))
  ```
- **`is_fatal_status(status)` / `status_name(status)`**
  ```python
  cur = bot.get_status()["local"]
  print(status_name(cur), is_fatal_status(cur))
  ```

---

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
