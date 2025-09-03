# 📤 FileUploadProject

A decentralized **file upload and storage platform** where users can **upload files via Pinata (IPFS)** and interact with them securely on Ethereum.
The project integrates **React.js**, **Tailwind CSS**, **Hardhat**, and **MetaMask** for a seamless blockchain-enabled file storage experience.

---

## ✨ Features

* 📂 **Upload Files** → Upload and pin files to **IPFS via Pinata**
* 🔗 **On-Chain References** → Store IPFS hashes inside Ethereum smart contracts
* 👛 **Wallet Integration** → Authenticate and sign with **MetaMask**
* 🎨 **Modern UI** → Built with React.js + Tailwind CSS
* 🛠️ **Smart Contracts** → Managed via Hardhat

---

## 🚀 Tech Stack

* **Frontend:** React.js + Tailwind CSS
* **Blockchain:** Solidity + Hardhat
* **Storage:** Pinata (IPFS)
* **Wallet Integration:** MetaMask + Ethers.js
* **Testing:** Mocha + Chai
* **Package Manager:** npm

---

## 📂 Project Structure

```bash
fileuploadproject/
│── client/              # React + Tailwind frontend
│   ├── src/
│   │   ├── components/  # UI components
│   │   ├── pages/       # Upload & Dashboard pages
│   │   ├── utils/       # ABI + Pinata helpers
│   │   └── App.jsx
│   └── package.json
│
│── contracts/           # Solidity smart contracts
│   └── FileStorage.sol  # Contract storing file metadata (hashes)
│
│── scripts/             # Deployment scripts
│── test/                # Contract tests
│── hardhat.config.js
│── package.json
│── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repo

```bash
git clone https://github.com/yourusername/fileuploadproject.git
cd fileuploadproject
```

### 2️⃣ Install dependencies

```bash
npm install
cd client && npm install
```

### 3️⃣ Setup Pinata

1. Create an account on [Pinata](https://www.pinata.cloud/)
2. Get your **API Key** and **API Secret**
3. Create a `.env` file in your project root:

```env
PINATA_API_KEY=your_api_key_here
PINATA_API_SECRET=your_api_secret_here
PINATA_JWT=your_pinata_jwt_token_here
```

### 4️⃣ Compile contracts

```bash
npx hardhat compile
```

### 5️⃣ Deploy contracts

```bash
npx hardhat run scripts/deploy.js --network localhost
```

### 6️⃣ Start frontend

```bash
cd client
npm run dev
```

---

## 📤 Upload Flow (Pinata + MetaMask)

1. User uploads file → File stored on **Pinata/IPFS**
2. Pinata returns **CID (hash)** → Stored in Ethereum smart contract
3. User confirms transaction via **MetaMask**
4. File hash can be retrieved on-chain for verification

---

## 🧪 Run Tests

```bash
npx hardhat test
```

---

## 📌 Roadmap

* [ ] Add user dashboard with uploaded file history
* [ ] Integrate file preview support (PDF, images, audio)
* [ ] Add encryption before upload for privacy
* [ ] Multi-chain support (Polygon, Arbitrum, etc.)

---

## 🤝 Contributing

Contributions are welcome! Fork the repo, create a new branch, and submit a PR.

---

## 📜 License

This project is licensed under the **MIT License**.
