# MetaMask Wallet Connect — Implementation Guide

## Overview
Add a "Connect Wallet" button to the ReportPage that connects to MetaMask using the native `window.ethereum` API and displays the connected wallet address.

---

## Step 1: Install ethers.js in the frontend

```bash
cd frontend
npm install ethers@^6.14.3
```

> ethers.js is installed as a project dependency for future blockchain interactions (balance queries, transactions, etc). The wallet connection itself uses the native `window.ethereum` API directly for maximum compatibility with MetaMask.

---

## Step 2: Create the `useWallet` hook

**New file:** `frontend/src/hooks/useWallet.js`

```js
import { useState, useEffect, useCallback } from 'react';

export default function useWallet() {
  const [walletAddress, setWalletAddress] = useState('');
  const [isConnecting, setIsConnecting] = useState(false);
  const [error, setError] = useState('');

  const connectWallet = useCallback(async () => {
    setError('');

    if (!window.ethereum) {
      setError('MetaMask is not installed. Please install it from metamask.io');
      return;
    }

    setIsConnecting(true);
    try {
      const accounts = await window.ethereum.request({
        method: 'eth_requestAccounts',
      });
      if (accounts && accounts.length > 0) {
        setWalletAddress(accounts[0]);
      }
    } catch (err) {
      if (err.code === 4001) {
        setError('Connection rejected by user.');
      } else {
        setError('Failed to connect wallet: ' + err.message);
      }
    } finally {
      setIsConnecting(false);
    }
  }, []);

  const disconnectWallet = useCallback(() => {
    setWalletAddress('');
    setError('');
  }, []);

  useEffect(() => {
    if (!window.ethereum) return;

    const handleAccountsChanged = (accounts) => {
      if (accounts.length === 0) {
        disconnectWallet();
      } else {
        setWalletAddress(accounts[0]);
      }
    };

    window.ethereum.on('accountsChanged', handleAccountsChanged);

    return () => {
      window.ethereum.removeListener('accountsChanged', handleAccountsChanged);
    };
  }, [disconnectWallet]);

  return {
    walletAddress,
    isConnecting,
    error,
    connectWallet,
    disconnectWallet,
  };
}
```

**How it works:**
- `window.ethereum` is injected by MetaMask into the browser
- `eth_requestAccounts` opens the MetaMask popup asking the user to connect
- `accountsChanged` listener updates the address if the user switches accounts in MetaMask
- Error code `4001` = user clicked "Reject" in MetaMask

---

## Step 3: Add wallet connect to ReportPage

**File:** `frontend/src/components/ReportPage/ReportPage.js`

Add the import:
```js
import useWallet from '../../hooks/useWallet';
```

Inside the component, call the hook:
```js
const wallet = useWallet();
```

Add this JSX **between the header and the form**:
```jsx
<div className="wallet-connect-section">
  {!wallet.walletAddress ? (
    <button
      className="btn-connect"
      onClick={wallet.connectWallet}
      disabled={wallet.isConnecting}
    >
      {wallet.isConnecting ? 'Connecting...' : 'Connect Wallet'}
    </button>
  ) : (
    <div className="wallet-connected">
      <span className="wallet-address">
        {wallet.walletAddress.slice(0, 6)}...{wallet.walletAddress.slice(-4)}
      </span>
      <button className="btn-disconnect" onClick={wallet.disconnectWallet}>
        Disconnect
      </button>
    </div>
  )}
  {wallet.error && <p className="error">{wallet.error}</p>}
</div>
```

---

## Step 4: Add CSS styles

**File:** `frontend/src/components/ReportPage/ReportPage.css`

Add these styles:
```css
.wallet-connect-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1em;
  background-color: #121417;
  gap: 0.5em;
}

.wallet-connected {
  display: flex;
  align-items: center;
  gap: 1em;
}

.wallet-address {
  padding: 0.5rem 1rem;
  background-color: #2C2F36;
  border-radius: 8px;
  color: #F9B64D;
  font-weight: 600;
  font-family: monospace;
}

.btn-connect {
  height: 42px;
  padding: 0 1.5rem;
  background-color: #F9B64D;
  color: black;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-connect:hover {
  background-color: #FBBF24;
}

.btn-connect:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-disconnect {
  height: 42px;
  padding: 0 1.5rem;
  background-color: #6c757d;
  color: white;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-disconnect:hover {
  background-color: #5a6268;
}
```

Add to the existing `@media(max-width: 768px)` block:
```css
.btn-connect,
.btn-disconnect {
  width: 100%;
  max-width: none;
}
```

---

## Step 5: Backend setup (dotenv)

**File:** `backend/src/api.js` — add at the top:
```js
require('dotenv').config({ path: require('path').resolve(__dirname, '../../.env') });
```

**File:** `backend/src/database/db.js` — remove deprecated options:
```js
await mongoose.connect(mongoURI);
```

**File:** `.env` — set local MongoDB:
```
MONGO_URI=mongodb://localhost:27017/ai_banker
JWT_SECRET=your_secret_here
```

---

## Files changed summary

| File | Action | Purpose |
|------|--------|---------|
| `frontend/src/hooks/useWallet.js` | Created | MetaMask connection hook |
| `frontend/src/components/ReportPage/ReportPage.js` | Modified | Added Connect/Disconnect UI |
| `frontend/src/components/ReportPage/ReportPage.css` | Modified | Button and layout styles |
| `backend/src/api.js` | Modified | Added dotenv loading |
| `backend/src/database/db.js` | Modified | Removed deprecated Mongoose options |
| `.env` | Created | Local MongoDB + JWT secret |

---

## How to test

1. Run `npm install` from root
2. Start backend: `npm run start:backend`
3. Start frontend: `npm run start:frontend`
4. Open http://localhost:3000, go to Report page
5. Click "Connect Wallet" — MetaMask popup opens
6. Approve — wallet address shows as `0x1234...abcd`
7. Click "Disconnect" — clears the address
