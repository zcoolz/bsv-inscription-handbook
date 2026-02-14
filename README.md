# BSV Inscription Handbook

A practical guide to inscribing data on the BSV blockchain using bsv.js. Learn wallets, OP_RETURN transactions, Merkle trees, hierarchical indexing, and on-chain identities.

**Based on production code from [BSV Bible](https://bsvbible.club)** — 146 books, 2,551 chapters, 67,924 verses permanently on-chain for ~$1.05 USD.

---

## Table of Contents

1. [Setup](#setup)
2. [Generate a Wallet](#generate-a-wallet)
3. [Check Balance & UTXOs](#check-balance--utxos)
4. [Write Data with OP_RETURN](#write-data-with-op_return)
5. [Broadcast Transactions](#broadcast-transactions)
6. [Read Data Back from Chain](#read-data-back-from-chain)
7. [Hierarchical Indexing](#hierarchical-indexing)
8. [Merkle Trees for Large Documents](#merkle-trees-for-large-documents)
9. [On-Chain Identities](#on-chain-identities)
10. [Best Practices](#best-practices)

---

## Setup

```bash
npm init -y
npm install bsv node-fetch
```

For Node.js 18+, you may need to use `node-fetch@2` or native fetch.

```javascript
const bsv = require('bsv');
const fetch = require('node-fetch');
```

---

## Generate a Wallet

A BSV wallet is just a private key. From the private key, you derive the public key and address.

```javascript
const bsv = require('bsv');

// Generate new private key
const privateKey = new bsv.PrivateKey();

// Export as WIF (Wallet Import Format) - this is your secret key
const wif = privateKey.toWIF();

// Derive address (where you receive BSV)
const address = privateKey.toPublicKey().toAddress().toString();

console.log('Address:', address);
console.log('WIF (KEEP SECRET):', wif);
```

**Output:**
```
Address: 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
WIF (KEEP SECRET): L1aW4aubDFB7yfras...
```

**Store these in `.env`:**
```
WALLET_WIF=L1aW4aubDFB7yfras...
WALLET_ADDRESS=1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
```

**Important:** Fund the address with BSV before you can write data. Send a small amount (10,000-50,000 satoshis) to start.

---

## Check Balance & UTXOs

Before creating transactions, you need to know your available UTXOs (unspent transaction outputs).

### Check Balance

```javascript
async function getBalance(address) {
    const response = await fetch(
        `https://api.whatsonchain.com/v1/bsv/main/address/${address}/balance`
    );
    const data = await response.json();
    return (data.confirmed || 0) + (data.unconfirmed || 0);
}

// Usage
const balance = await getBalance('1YourAddressHere...');
console.log('Balance:', balance, 'satoshis');
```

### Fetch UTXOs

```javascript
async function fetchUTXOs(address) {
    const response = await fetch(
        `https://api.whatsonchain.com/v1/bsv/main/address/${address}/unspent`
    );
    const utxos = await response.json();

    return utxos.map(u => ({
        txId: u.tx_hash,
        outputIndex: u.tx_pos,
        satoshis: u.value,
        script: bsv.Script.buildPublicKeyHashOut(
            bsv.Address.fromString(address)
        ).toHex()
    }));
}

// Usage
const utxos = await fetchUTXOs('1YourAddressHere...');
console.log('Available UTXOs:', utxos.length);
```

---

## Write Data with OP_RETURN

OP_RETURN lets you embed arbitrary data in a transaction. The data is stored on-chain forever but doesn't create spendable outputs.

### Basic OP_RETURN Transaction

```javascript
async function inscribeData(wif, address, data) {
    const privateKey = bsv.PrivateKey.fromWIF(wif);
    const dataBuffer = Buffer.from(JSON.stringify(data), 'utf8');

    // Fetch UTXOs
    const utxos = await fetchUTXOs(address);
    if (utxos.length === 0) throw new Error('No UTXOs - wallet needs funding');

    // Create transaction
    const tx = new bsv.Transaction();

    // Add inputs (UTXOs)
    for (const utxo of utxos) {
        tx.from(new bsv.Transaction.UnspentOutput({
            txid: utxo.txId,
            vout: utxo.outputIndex,
            satoshis: utxo.satoshis,
            scriptPubKey: utxo.script
        }));
    }

    // Calculate fee (1 sat/byte is standard)
    const estimatedSize = 10 + (utxos.length * 148) + 34 + dataBuffer.length + 11;
    const fee = Math.ceil(estimatedSize * 1);

    // Add change output (send remaining back to yourself)
    const totalInput = tx.inputAmount;
    const changeAmount = totalInput - fee;

    if (changeAmount < 546) {
        throw new Error(`Insufficient funds: need ~${fee} sats, have ${totalInput}`);
    }

    tx.addOutput(new bsv.Transaction.Output({
        script: bsv.Script.buildPublicKeyHashOut(privateKey.toPublicKey().toAddress()),
        satoshis: changeAmount
    }));

    // Add OP_RETURN with data
    const opReturnScript = new bsv.Script()
        .add(bsv.Opcode.OP_FALSE)
        .add(bsv.Opcode.OP_RETURN)
        .add(Buffer.from('MYPROTOCOL', 'utf8'))  // Your protocol prefix
        .add(dataBuffer);

    tx.addOutput(new bsv.Transaction.Output({
        script: opReturnScript,
        satoshis: 0
    }));

    // Sign the transaction
    tx.sign(privateKey);

    return tx.serialize();
}
```

### Example: Inscribe a Document

```javascript
const document = {
    p: 'DOCS1',           // Protocol prefix
    v: 1,                 // Version
    title: 'My Document',
    content: 'This text will live forever on the blockchain.',
    ts: new Date().toISOString()
};

const txHex = await inscribeData(
    process.env.WALLET_WIF,
    process.env.WALLET_ADDRESS,
    document
);

console.log('Transaction hex:', txHex);
// Now broadcast this hex to the network
```

---

## Broadcast Transactions

After building and signing a transaction, broadcast it to the BSV network.

```javascript
async function broadcastTx(txHex) {
    // Try multiple APIs for redundancy
    const apis = [
        {
            name: 'WhatsOnChain',
            url: 'https://api.whatsonchain.com/v1/bsv/main/tx/raw',
            body: JSON.stringify({ txhex: txHex }),
            contentType: 'application/json'
        },
        {
            name: 'Gorilla Pool',
            url: 'https://mapi.gorillapool.io/mapi/tx',
            body: JSON.stringify({ rawtx: txHex }),
            contentType: 'application/json'
        }
    ];

    for (const api of apis) {
        try {
            const response = await fetch(api.url, {
                method: 'POST',
                headers: { 'Content-Type': api.contentType },
                body: api.body
            });

            const responseText = await response.text();

            if (response.ok) {
                if (api.name === 'Gorilla Pool') {
                    const json = JSON.parse(responseText);
                    if (json.returnResult === 'success' || json.txid) {
                        return { success: true, txId: json.txid };
                    }
                } else {
                    // WhatsOnChain returns txid directly
                    return { success: true, txId: responseText.replace(/"/g, '').trim() };
                }
            }
        } catch (error) {
            console.log(`${api.name} failed:`, error.message);
        }
    }

    return { success: false, error: 'All broadcast APIs failed' };
}

// Usage
const result = await broadcastTx(txHex);
if (result.success) {
    console.log('Transaction ID:', result.txId);
    console.log('View on WhatsOnChain:', `https://whatsonchain.com/tx/${result.txId}`);
}
```

---

## Read Data Back from Chain

Once data is on-chain, anyone can read it by fetching the transaction and parsing the OP_RETURN.

### Fetch Transaction

```javascript
async function fetchTransaction(txId) {
    const response = await fetch(
        `https://api.whatsonchain.com/v1/bsv/main/tx/${txId}`
    );
    if (!response.ok) return null;
    return await response.json();
}
```

### Parse OP_RETURN Data

```javascript
function parseOpReturn(scriptHex) {
    let pos = 0;

    // Skip OP_FALSE if present
    if (scriptHex.substring(pos, pos + 2) === '00') pos += 2;

    // Check for OP_RETURN (0x6a)
    if (scriptHex.substring(pos, pos + 2) !== '6a') return null;
    pos += 2;

    // Skip protocol prefix pushdata
    const prefixPush = parseInt(scriptHex.substring(pos, pos + 2), 16);
    pos += 2;
    if (prefixPush <= 0x4b) {
        pos += prefixPush * 2;
    } else if (prefixPush === 0x4c) {
        const len = parseInt(scriptHex.substring(pos, pos + 2), 16);
        pos += 2 + len * 2;
    }

    // Read data pushdata length
    const dataPush = parseInt(scriptHex.substring(pos, pos + 2), 16);
    pos += 2;

    let dataLen;
    if (dataPush <= 0x4b) {
        dataLen = dataPush;
    } else if (dataPush === 0x4c) {  // OP_PUSHDATA1
        dataLen = parseInt(scriptHex.substring(pos, pos + 2), 16);
        pos += 2;
    } else if (dataPush === 0x4d) {  // OP_PUSHDATA2
        const low = parseInt(scriptHex.substring(pos, pos + 2), 16);
        const high = parseInt(scriptHex.substring(pos + 2, pos + 4), 16);
        dataLen = low + (high << 8);
        pos += 4;
    } else if (dataPush === 0x4e) {  // OP_PUSHDATA4
        const b0 = parseInt(scriptHex.substring(pos, pos + 2), 16);
        const b1 = parseInt(scriptHex.substring(pos + 2, pos + 4), 16);
        const b2 = parseInt(scriptHex.substring(pos + 4, pos + 6), 16);
        const b3 = parseInt(scriptHex.substring(pos + 6, pos + 8), 16);
        dataLen = b0 + (b1 << 8) + (b2 << 16) + (b3 << 24);
        pos += 8;
    } else {
        return null;
    }

    // Extract and decode data
    const dataHex = scriptHex.substring(pos, pos + dataLen * 2);
    const dataStr = Buffer.from(dataHex, 'hex').toString('utf8');

    // Parse JSON
    const jsonStart = dataStr.indexOf('{');
    if (jsonStart >= 0) {
        return JSON.parse(dataStr.substring(jsonStart));
    }
    return JSON.parse(dataStr);
}
```

### Complete Read Example

```javascript
async function readFromChain(txId) {
    const tx = await fetchTransaction(txId);
    if (!tx) return null;

    // Find the OP_RETURN output (value = 0)
    const opReturn = tx.vout?.find(out => out.value === 0);
    if (!opReturn) return null;

    const scriptHex = opReturn.scriptPubKey?.hex;
    if (!scriptHex) return null;

    return parseOpReturn(scriptHex);
}

// Usage
const data = await readFromChain('cf53cae0cf36ffe8333c7ada3416e897ae8ff11d6acc7c1905cabd725a089157');
console.log(data);
```

---

## Hierarchical Indexing

For large works (like a book with many chapters), use a **master index** pattern:

1. Upload each chapter as a separate transaction
2. Create a master index that maps chapter keys to transaction IDs
3. Anyone with the master index txId can access the entire work

### Chapter Transaction

```javascript
// Upload one chapter
const chapterData = {
    p: 'BOOK1',
    book: 'Genesis',
    chapter: 1,
    content: ['In the beginning...', 'And the earth was...'],
    ts: new Date().toISOString()
};

const result = await inscribeAndBroadcast(chapterData);
// result.txId = 'abc123...'
```

### Master Index

After uploading all chapters, create the master index:

```javascript
// Build index mapping chapters to their txIds
const masterIndex = {
    p: 'BOOK1-INDEX',
    v: 1,
    title: 'My Complete Book',
    chapters: {
        'Genesis_1': 'abc123def456...',
        'Genesis_2': 'def456abc789...',
        'Genesis_3': 'ghi789jkl012...',
        // ... all chapters
    },
    ts: new Date().toISOString()
};

const indexResult = await inscribeAndBroadcast(masterIndex);
console.log('Master Index TxId:', indexResult.txId);
// This single txId = access to entire book
```

### Reading with the Index

```javascript
async function readChapter(masterIndexTxId, bookName, chapterNum) {
    // 1. Fetch master index
    const index = await readFromChain(masterIndexTxId);

    // 2. Look up chapter txId
    const chapterKey = `${bookName}_${chapterNum}`;
    const chapterTxId = index.chapters[chapterKey];

    if (!chapterTxId) throw new Error('Chapter not found');

    // 3. Fetch chapter content
    return await readFromChain(chapterTxId);
}

// Usage
const genesis1 = await readChapter(
    'cf53cae0...',  // Master index txId
    'Genesis',
    1
);
console.log(genesis1.content);
```

---

## Merkle Trees for Large Documents

When a document is too large for a single transaction (~100KB limit), split it and use a Merkle tree for verification.

### Split Large Data

```javascript
function splitIntoChunks(data, maxChunkSize = 50000) {
    const json = JSON.stringify(data);
    const chunks = [];

    for (let i = 0; i < json.length; i += maxChunkSize) {
        chunks.push(json.substring(i, i + maxChunkSize));
    }

    return chunks;
}
```

### Compute Merkle Root

```javascript
const crypto = require('crypto');

function sha256(data) {
    return crypto.createHash('sha256').update(data).digest('hex');
}

function computeMerkleRoot(chunks) {
    // Hash each chunk
    let hashes = chunks.map(chunk => sha256(chunk));

    // Build tree
    while (hashes.length > 1) {
        const nextLevel = [];
        for (let i = 0; i < hashes.length; i += 2) {
            const left = hashes[i];
            const right = hashes[i + 1] || left;  // Duplicate if odd
            nextLevel.push(sha256(left + right));
        }
        hashes = nextLevel;
    }

    return hashes[0];
}
```

### Upload with Merkle Proof

```javascript
async function uploadLargeDocument(data) {
    const chunks = splitIntoChunks(data);
    const merkleRoot = computeMerkleRoot(chunks);

    // Upload each chunk
    const chunkTxIds = [];
    for (let i = 0; i < chunks.length; i++) {
        const chunkData = {
            p: 'DOCS1-CHUNK',
            merkleRoot: merkleRoot,
            index: i,
            total: chunks.length,
            data: chunks[i]
        };
        const result = await inscribeAndBroadcast(chunkData);
        chunkTxIds.push(result.txId);
    }

    // Upload manifest
    const manifest = {
        p: 'DOCS1-MANIFEST',
        merkleRoot: merkleRoot,
        chunks: chunkTxIds,
        ts: new Date().toISOString()
    };

    return await inscribeAndBroadcast(manifest);
}
```

---

## On-Chain Identities

Create a persistent on-chain identity by publishing a profile transaction.

### Create Identity

```javascript
const identity = {
    p: 'ID1',                           // Identity protocol
    v: 1,
    type: 'profile',
    name: 'Satoshi',
    bio: 'Building things on BSV',
    pubkey: privateKey.toPublicKey().toString(),
    ts: new Date().toISOString()
};

const result = await inscribeAndBroadcast(identity);
console.log('Identity TxId:', result.txId);
```

### Link Content to Identity

```javascript
const signedContent = {
    p: 'ID1',
    type: 'post',
    identity: 'abc123...',              // Your identity txId
    content: 'Hello, blockchain!',
    signature: signMessage(privateKey, 'Hello, blockchain!'),
    ts: new Date().toISOString()
};
```

### Sign Messages

```javascript
function signMessage(privateKey, message) {
    const hash = bsv.crypto.Hash.sha256(Buffer.from(message));
    const signature = bsv.crypto.ECDSA.sign(hash, privateKey);
    return signature.toString('hex');
}

function verifySignature(publicKeyHex, message, signatureHex) {
    const publicKey = bsv.PublicKey.fromString(publicKeyHex);
    const hash = bsv.crypto.Hash.sha256(Buffer.from(message));
    const signature = bsv.crypto.Signature.fromString(signatureHex);
    return bsv.crypto.ECDSA.verify(hash, signature, publicKey);
}
```

---

## Best Practices

### 1. Always Verify After Broadcast

```javascript
async function verifyOnChain(txId, expectedData, maxRetries = 3) {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
        await new Promise(r => setTimeout(r, 3000));  // Wait for propagation

        const data = await readFromChain(txId);
        if (data && JSON.stringify(data) === JSON.stringify(expectedData)) {
            return { success: true };
        }

        if (attempt < maxRetries) {
            console.log(`Verify attempt ${attempt} failed, retrying...`);
        }
    }
    return { success: false, error: 'Verification failed' };
}
```

### 2. Use a Protocol Prefix

Always start your OP_RETURN with a unique protocol prefix so your data is identifiable:

```javascript
const opReturnScript = new bsv.Script()
    .add(bsv.Opcode.OP_FALSE)
    .add(bsv.Opcode.OP_RETURN)
    .add(Buffer.from('MYAPP1', 'utf8'))  // Your protocol
    .add(dataBuffer);
```

### 3. Handle Retries with Backoff

```javascript
async function withRetry(fn, maxRetries = 3) {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
        try {
            return await fn();
        } catch (error) {
            if (attempt === maxRetries) throw error;
            const delay = Math.pow(2, attempt) * 1000;
            await new Promise(r => setTimeout(r, delay));
        }
    }
}
```

### 4. Track Your Transactions

Maintain a local index of what you've uploaded:

```javascript
const fs = require('fs');

function saveTxIndex(index, path = './tx-index.json') {
    fs.writeFileSync(path, JSON.stringify(index, null, 2));
}

function loadTxIndex(path = './tx-index.json') {
    if (fs.existsSync(path)) {
        return JSON.parse(fs.readFileSync(path, 'utf8'));
    }
    return {};
}
```

### 5. Fee Calculation

Standard BSV fee is 1 sat/byte. Estimate transaction size:

```javascript
function estimateFee(utxoCount, dataSize) {
    // Base: 10 bytes
    // Per input: ~148 bytes
    // Change output: 34 bytes
    // OP_RETURN overhead: ~11 bytes
    const size = 10 + (utxoCount * 148) + 34 + dataSize + 11;
    return Math.ceil(size * 1);  // 1 sat/byte
}
```

---

## Resources

- [BSV Bible](https://bsvbible.club) - Production example with 67,924 verses on-chain
- [WhatsOnChain API](https://developers.whatsonchain.com/) - Blockchain explorer API
- [bsv.js Documentation](https://docs.moneybutton.com/docs/bsv-overview.html)
- [BSV Wiki](https://wiki.bitcoinsv.io/)

---

## License

MIT - Use this knowledge freely.

---

*Built with lessons learned from inscribing the complete Bible on BSV for $1.05.*
