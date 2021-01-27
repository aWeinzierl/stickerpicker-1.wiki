In addition to the sticker picker widget itself, this project includes some
utility scripts you can use to import and create sticker packs.

## Setup

To get started, install the dependencies for using the commands:

1. Make sure you have Python 3.6 or higher.
2. Clone the repo (`git clone https://github.com/maunium/stickerpicker.git`) and open the directory in the terminal (`cd stickerpicker`)
3. (Optional) Set up a virtual environment.
   1. Create:
      * Linux: `virtualenv -p python3 .venv`
      * Windows: `python3 -m venv ./venv`
   2. Activate:
      * Linux:  `source .venv/bin/activate`
      * Windows: `.\venv\Scripts\activate`
4. Install the utility commands and their dependencies:
   * Linux: `pip install .`
   * Windows: `python3 -m pip install -r .\requirements.txt`

## Importing packs from Telegram
To import packs from Telegram, simply run the following command with one or more t.me/addstickers/... URLs:
* Linux: `sticker-stickerimport <pack urls...>` 
* Windows: `python3 -m sticker.stickerimport <pack urls...>`

If you want to list the URLs of all your saved packs, use  
- Linux: `sticker-stickerimport --list`
- Windows: `python3 -m sticker.stickerimport --list`

This requires logging in with your account instead of a bot token.

Notes:
* The homeserver URL must include `https://`, i.e. `https://server.tld`, not `server.tld`
* On the first run, it'll prompt you to log in to Matrix and Telegram.
 * The Matrix URL and access token are stored in `config.json` by default.
 * The Telethon session data is stored in `sticker-stickerimport.session` by default.
* By default, the pack data will be written to `web/packs/`.
* You can pass as many pack URLs as you want.
* You can re-run the command with the same URLs to update packs.

## Creating your own packs
1. Create a directory with your sticker images.
   * The file name (excluding extension) will be used as the caption.
   * The directory name will be used as the pack name/ID.
   * If you want the stickers to appear in a specific order, prefix them with
     `number-`, e.g. `01-Cat.png`. The number and dash won't be included in the
     caption.
2. Run 
   * Linux: `sticker-pack <pack directory>`
   * Windows: `python3 -m sticker.pack <pack directory>`

   Notes:
   * If you want to override the pack displayname, pass `--title <custom title>`.
   * Pass `--add-to-index web/packs/` if you want to automatically add the
     generated pack to your sticker picker.