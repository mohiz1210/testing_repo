# testing_repo

A static Python fixture for testing QuantumReady AI's public GitHub scanner.

1. Sign in to the [QuantumReady AI workspace](https://quantum-ready-ai.vercel.app).
2. Open **Crypto inventory**, paste `https://github.com/mohiz1210/testing_repo`, and choose **Scan GitHub repo**.
3. Filter by algorithm or open **Migration review** and ask about `RSA`.

| Expected result | Count |
| --- | ---: |
| Source files scanned | 5 |
| API references | 9 |
| Files with evidence | 4 |
| Scan issues | 0 |

RSA, DH, and AES-GCM should each show two references. EC should show three.
Searching for `plain_app.py` should return no findings. The crypto blocks are
disabled so the files provide scan evidence without generating keys or parameters.
