# Decipher-Framework

An interactive terminal toolkit for classical ciphers and encodings. It's handy for CTF warm-ups and for learning how these ciphers work.

![Python](https://img.shields.io/badge/python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

## Supported algorithms

| Option | Algorithm | Modes |
| --- | --- | --- |
| 1 | Caesar cipher (any shift) | encode / decode |
| 2 | ROT13 | encode / decode (same operation) |
| 3 | Vigenère cipher | encode / decode with a key |
| 4 | Base64 | encode / decode |
| 5 | Morse code | encode / decode (`/` separates words) |

## Install

```bash
git clone https://github.com/Cyb0rgbytes/Decipher-Framework.git
cd Decipher-Framework
pip install -r requirements.txt
```

## Usage

```bash
python3 Decipher-Framework.py
```

Pick an option from the menu, choose encode or decode, and enter your text. The result appears in a panel, and the menu returns until you choose `0` to exit.

```text
Enter your choice [0/1/2/3/4/5] (0): 3
Select mode [encode/decode] (encode): encode
Enter text: attack at dawn
Enter key: lemon
╭──────────────────────────╮
│ Result:                  │
│ lxfopv ef rnhr           │
╰──────────────────────────╯
```

## Roadmap

- Non-interactive CLI flags for scripting (`--cipher vigenere --key lemon --decode`)
- Caesar brute force and frequency analysis
- XOR, Atbash and hex/binary conversions

## License

MIT
