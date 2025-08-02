# XRP-Vulture
XRP VULTURE is a simple brute-force scanner for the Ripple (XRP) blockchain 
## ⚙️ Features

- 🔀 Random, sequential, or hybrid scan modes
- ⚡ Multicore support (auto-detects all CPU cores)
- 📡 Real-time stats and key rate tracking
- 🎯 Target match detection with full logging
- 🧠 Deterministic seed scanning (sequential mode)
- 🔐 Private key and seed are saved on match

---

## 📦 Requirements

- Python **3.9+**
- Install dependencies:

```
pip install xrpl
```



🚀 Usage

```
python xrpvulture.py
```

## CLI Flow:

    Choose scan mode:

        1 = Random
        2 = Sequential
        3 = Hybrid (Random + Sequential)

    Provide path to a text file of target XRP addresses, one per line.

    (Sequential / Hybrid) Input a starting seed string (used to deterministically generate search range).```


📁 Example Target File
```
rUocf1ixKzTuEe34kmVhRvGqNCofY1NJzV
rJ3gZx2kF6N5Rw3EKm2tnTJU1iHjSEYVRt
rEb8TK3gBgk5auZkwc6sHnwrGVJH8DuaLh
```

📝 Output Example

🛑 MATCH FOUND! Address: rJ3gZx2kF...<br>
🔑 Private Key: xxxxxxxxxxxxxxxxxxxxxxxxxx<br>
🌱 Seed: sn3nxiW7v8KXzPzAqzyHXbSSKNuN9<br>
📝 Saved to match_rJ3gZx2kF_timestamp.txt<br>

Matches are saved in timestamped .txt files with full recovery data.

🛡️ Legal Disclaimer

    This tool is provided for educational and research purposes only.
    You are responsible for complying with all laws and regulations in your jurisdiction.
    The developer assumes no liability for misuse, abuse, or illegal activity.

⭐ Support the Project

Star this repo if you find it useful. Contributions, issues, and ideas are welcome.
