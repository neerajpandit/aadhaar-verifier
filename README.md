
# Aadhaar-Verifier

A lightweight, dependency-free npm package to validate Indian Aadhaar numbers using the Verhoeff checksum algorithm. It checks for a correct 12-digit numeric format and a valid checksum as per UIDAI specifications, without verifying ownership or querying UIDAI databases.

If you want a short npm-style description or a GitHub repo tagline, I can tweak this to fit perfectly.
## API Reference

#### Get all items

```http
import { isValidAadhaar } from "aadhaar-validator";

isValidAadhaar("123412341234"); // true
isValidAadhaar("111122223333"); // false

```


## Run Locally

Clone the project

```bash
  git clone https://github.com/neerajpandit/aadhaar-verifier.git
```

Go to the project directory

```bash
  cd aadhaar-verifier
```

Install dependencies

```bash
  npm install
```

Start the server

```bash
  npm run start
```


## License

[MIT](https://choosealicense.com/licenses/mit/)


## Authors

- [@neerajpandit](https://www.github.com/neerajpandit)



## ✨ Features

✔️ Verhoeff checksum validation

✔️ No external dependencies

✔️ Fast & lightweight

✔️ Works in Node.js & modern browsers

✔️ ES Module support
## ⚠️ Disclaimer

This package only validates the Aadhaar number format and checksum.

It:

❌ Does NOT authenticate a person

❌ Does NOT verify Aadhaar with UIDAI

❌ Should NOT be used as legal proof

Use this package only for input validation purposes.
## 🛡️ Security & Privacy

No network calls

No data storage

No logging

No Aadhaar data is transmitted or saved

Safe to use in frontend and backend applications.
## 🧪 Example Use Cases

Form validation

User input verification

Pre-submission checks

Preventing invalid Aadhaar entries