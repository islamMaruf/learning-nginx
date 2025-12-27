# Cryptography in NGINX: TLS Protocols, Cipher Suites, and Security

## 1. Concept Overview

### Why Cryptography Matters

**Cryptography** protects your web traffic from eavesdropping, tampering, and impersonation through mathematical algorithms that encrypt and authenticate data.

**The Problem Without Encryption**:

```
Coffee Shop Scenario:

User connects to WiFi
  ↓
User visits: http://bank.com
  ↓
Enters: username=alice, password=secret123
  ↓
Data transmitted: Plain text over WiFi
  ↓
Attacker with Wireshark: Captures all traffic
  ↓
Result: Attacker sees username and password in plain text

Attack successful: Account compromised

With HTTPS:
User visits: https://bank.com
  ↓
Data encrypted: [unreadable gibberish]
  ↓
Attacker captures: Encrypted data only
  ↓
Result: Attacker can't decrypt
Attack failed: Account safe
```

**Three Pillars of Cryptography**:

```
1. Confidentiality (Encryption):
   Problem: Anyone can read data in transit
   Solution: Encrypt with algorithms (AES, ChaCha20)
   Result: Only sender and receiver can read
   
   Example:
     Plain: "password123"
     Encrypted: "xK9mP2qL7nF3vB8z"
     Eavesdropper sees: Meaningless data

2. Integrity (Hashing):
   Problem: Attacker can modify data in transit
   Solution: Hash algorithms (SHA-256, SHA-384)
   Result: Any modification detected
   
   Example:
     Original: "Transfer $100"
     Hash: "a3c5e7f2..."
     
     Modified: "Transfer $100,000"
     Hash: "f9b2d4c8..." (different!)
     
     Receiver: Detects modification, rejects

3. Authentication (Digital Signatures):
   Problem: Attacker can impersonate server
   Solution: Certificates signed by trusted CA
   Result: Browser verifies server identity
   
   Example:
     Claim: "I'm bank.com"
     Certificate: Signed by trusted CA
     Browser: Verifies signature
     Result: Identity confirmed
```

---

## 2. Core Theory

### TLS Protocol Versions

**Evolution of TLS/SSL**:

```
SSL 2.0 (1995):
  Status: Broken, deprecated
  Vulnerabilities: DROWN, POODLE
  Use: Never ✗

SSL 3.0 (1996):
  Status: Broken, deprecated
  Vulnerabilities: POODLE
  Use: Never ✗

TLS 1.0 (1999):
  Status: Deprecated (2020)
  Vulnerabilities: BEAST, downgrade attacks
  Use: Legacy only, avoid

TLS 1.1 (2006):
  Status: Deprecated (2020)
  Improvements: Protection against BEAST
  Use: Legacy only, avoid

TLS 1.2 (2008):
  Status: Current standard
  Features:
    - SHA-256 hash functions
    - Authenticated encryption (GCM)
    - Multiple cipher suites
  Use: Yes, production ✓

TLS 1.3 (2018):
  Status: Modern standard
  Features:
    - Faster handshake (1-RTT vs 2-RTT)
    - 0-RTT resumption (instant reconnect)
    - Removed weak algorithms
    - Forward secrecy mandatory
    - Simpler, more secure
  Use: Yes, preferred ✓

Recommendation:
  Enable: TLS 1.2 and 1.3
  Disable: Everything else
```

**TLS 1.2 vs 1.3 Handshake**:

```
TLS 1.2 Handshake (2 round trips):

Round Trip 1:
  Client → Server: ClientHello
  Server → Client: ServerHello, Certificate, ServerKeyExchange
  
Round Trip 2:
  Client → Server: ClientKeyExchange, ChangeCipherSpec, Finished
  Server → Client: ChangeCipherSpec, Finished

Total time: ~200 ms (2 × 100 ms round trips)

TLS 1.3 Handshake (1 round trip):

Round Trip 1:
  Client → Server: ClientHello + KeyShare
  Server → Client: ServerHello + KeyShare + Certificate + Finished
  
  Encrypted application data can be sent immediately!

Total time: ~100 ms (1 × 100 ms round trip)

Speed improvement: 2x faster connection establishment
```

**0-RTT Resumption (TLS 1.3)**:

```
First Connection:
  Client → Server: Full handshake (1-RTT)
  Server → Client: Session ticket
  
Subsequent Connections (within ticket lifetime):
  Client → Server: 
    - Early data (application request)
    - Session ticket
    - 0 round trips!
  
  Server → Client:
    - Encrypted response immediately
    - No handshake delay

Total time: 0 ms handshake overhead

Caution: 0-RTT vulnerable to replay attacks
  Only use for: Idempotent requests (GET)
  Don't use for: State-changing requests (POST)
```

### Cipher Suites

**What is a Cipher Suite?** (Think of it as a recipe for security)

A cipher suite is like a complete recipe that tells the browser and server:
- How to exchange keys securely
- How to verify identity
- How to encrypt messages
- How to check for tampering

**Cipher Suite Components** (Breaking down the fancy name):

```
Example: TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384

Let's decode this step by step:

┌──────────────────────────────────────────────────────────┐
│  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384                   │
│   │    │    │    │     │   │   │    │                    │
│   │    │    │    │     │   │   │    └─ Hash size        │
│   │    │    │    │     │   │   └────── Hash algorithm   │
│   │    │    │    │     │   └────────── Encryption mode  │
│   │    │    │    │     └────────────── Key size         │
│   │    │    │    └──────────────────── Encryption algo  │
│   │    │    └───────────────────────── Keyword          │
│   │    └────────────────────────────── Authentication   │
│   └─────────────────────────────────── Key exchange     │
│   └─────────────────────────────────── Protocol         │
└──────────────────────────────────────────────────────────┘

Now let's understand each piece:

1️⃣ TLS: Protocol
   What it is: The security protocol version
   Think of it like: The language being spoken
   Example: TLS (Transport Layer Security)

2️⃣ ECDHE: Key Exchange Method
   Full name: Elliptic Curve Diffie-Hellman Ephemeral
   What it does: Creates a shared secret between browser and server
   
   Think of it like: Two people mixing paint colors
   - Each person picks a private color
   - They share mixed colors publicly
   - They both end up with same final color
   - But observers can't recreate it!
   
   "Ephemeral" means: New keys every session
   Benefit: If today's key is stolen, yesterday's messages stay safe

3️⃣ RSA: Authentication Method
   What it does: Proves the server is who it claims to be
   Think of it like: Checking someone's driver's license
   
   How it works:
   - Server has certificate (ID card)
   - Certificate signed with RSA
   - Browser verifies signature
   - Result: "Yes, this is really example.com"
   
   Alternative: ECDSA (smaller, faster, but same security)

4️⃣ AES_256_GCM: Encryption
   Let's break this down further:
   
   AES: Advanced Encryption Standard
   - Most popular encryption algorithm
   - Used by governments, banks, military
   - Extremely secure and fast
   
   256: Key size in bits
   - Bigger number = more secure
   - 256 bits = 2^256 possible keys
   - Would take billions of years to crack!
   
   GCM: Galois/Counter Mode
   - Encryption mode (how AES is used)
   - Does TWO things at once:
     ✓ Encrypts data
     ✓ Detects if anyone tampered with it
   - Think: Like a sealed envelope with a tamper-evident seal

5️⃣ SHA384: Hashing/Message Authentication
   What it does: Creates a unique "fingerprint" of data
   
   384: Output size in bits
   
   Think of it like: A unique fingerprint
   - Same message = same fingerprint (always)
   - Different message = completely different fingerprint
   - Can't reverse engineer message from fingerprint
   
   Example:
   Input: "Hello" → SHA384: "59e1748777448c69..."
   Input: "Hello!" → SHA384: "a8f69c3d8234ab11..." (totally different!)
   
   Use: Verify messages haven't been modified
```

**Putting It All Together**:

```
When browser and server use this cipher suite:

1. ECDHE: They create a shared secret key
   (Without anyone else knowing it)

2. RSA: They verify each other's identity
   (Make sure they're talking to the right party)

3. AES-256-GCM: They encrypt all messages
   (Turn readable text into gibberish)
   
4. SHA384: They verify message integrity
   (Detect any tampering)

Result: Secure, authenticated, tamper-proof communication!
```

**Cipher Suite Security Levels**:

```
Excellent (Use These):

TLS 1.3:
  TLS_AES_256_GCM_SHA384
  TLS_CHACHA20_POLY1305_SHA256
  TLS_AES_128_GCM_SHA256
  
  Features:
    ✓ Forward secrecy (mandatory)
    ✓ Authenticated encryption
    ✓ Modern algorithms
    ✓ No weak crypto

TLS 1.2:
  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
  TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
  
  Features:
    ✓ ECDHE (forward secrecy)
    ✓ GCM/POLY1305 (authenticated encryption)

Good (Acceptable):
  TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384
  
  Features:
    ✓ Forward secrecy
    ✗ CBC mode (slower, BEAST vulnerable)

Bad (Avoid):
  TLS_RSA_WITH_AES_256_CBC_SHA
  
  Problems:
    ✗ No forward secrecy
    ✗ CBC mode
    ✗ SHA-1 (weak hash)

Broken (Never Use):
  TLS_RSA_WITH_RC4_128_MD5
  TLS_RSA_WITH_3DES_EDE_CBC_SHA
  
  Vulnerabilities:
    ✗ RC4 (broken stream cipher)
    ✗ 3DES (weak, slow)
    ✗ MD5 (broken hash)
    ✗ No forward secrecy
```

### Encryption Algorithms

**AES (Advanced Encryption Standard)** - The Gold Standard of Encryption

**What is AES?**
Think of AES like a super-sophisticated lock and key system. Just as a lock scrambles a door's mechanism so only the right key can open it, AES scrambles your data so only someone with the right key can unscramble it.

```
┌─────────────────────────────────────────────────────────┐
│                    AES Encryption                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Original Message:  "Hello World"                       │
│         ↓                                                │
│     [AES Lock]  ← Encryption Key: "MySecretKey123"     │
│         ↓                                                │
│  Encrypted:     "7f8a3c2e9d1b..." (gibberish)          │
│         ↓                                                │
│     [AES Unlock] ← Same Key: "MySecretKey123"          │
│         ↓                                                │
│  Original Message:  "Hello World" (recovered!)          │
│                                                          │
└─────────────────────────────────────────────────────────┘

Wrong key? Data stays scrambled forever!
```

**AES Basics for Beginners**:

```
Type: Block cipher
  What this means: Encrypts data in chunks (blocks)
  Block size: 128 bits (16 bytes) at a time
  
  Analogy: Like a paper shredder that processes
           one page at a time

Key Sizes: How long is the password?
  ┌────────────────────────────────────────┐
  │ AES-128: 128-bit key (16 characters)   │
  │ AES-192: 192-bit key (24 characters)   │
  │ AES-256: 256-bit key (32 characters)   │
  └────────────────────────────────────────┘
  
  Longer key = More secure (but also slower)
```

**How Secure is AES?** (Mind-Blowing Numbers)

```
AES-128 Security:
  Possible keys: 2^128 (340,282,366,920,938,463,463,374,607,431,768,211,456)
  
  To understand this number:
  - If you tried 1 TRILLION keys per second
  - It would take 10,790,283,070,806,014,188 YEARS
  - That's 10 quintillion years!
  - Universe is only 13.8 billion years old
  
  Status: ✓ Completely secure
  Used by: Military, governments, banks

AES-256 Security:
  Possible keys: 2^256
  
  This number is so large:
  - There are more possible keys than atoms in the universe
  - If every person on Earth (8 billion) tried
    1 billion keys per second since the Big Bang,
    they wouldn't have tested even 0.00000001% of possibilities
  
  Status: ✓ Even more secure (overkill for most uses)
  Used by: Top-secret government communications

Recommendation: AES-256 for maximum security,
                AES-128 perfectly fine for most uses

AES Modes:

GCM (Galois/Counter Mode):
  Type: Authenticated encryption
  Benefits:
    ✓ Encryption + authentication combined
    ✓ Parallel processing (fast)
    ✓ Detects tampering
  Use: Preferred for TLS
  
  Example:
    Input: "Hello World"
    Key: [256-bit key]
    Result: [encrypted] + [authentication tag]
    
    Tampered data: Tag verification fails
    Receiver: Rejects message

CBC (Cipher Block Chaining):
  Type: Encryption only
  Issues:
    ✗ Sequential processing (slower)
    ✗ Vulnerable to BEAST attack
    ✗ Padding oracle attacks
  Use: Avoid if possible

CTR (Counter Mode):
  Type: Stream cipher mode
  Benefits:
    ✓ Parallel processing
    ✓ No padding needed
  Issues:
    ✗ No authentication (requires separate MAC)
```

**ChaCha20-Poly1305**:

```
ChaCha20-Poly1305:
  Type: Stream cipher + authenticator
  Developer: Daniel J. Bernstein
  
  Advantages:
    ✓ Faster than AES on mobile (no AES-NI)
    ✓ Resistant to timing attacks
    ✓ Simpler implementation
    ✓ Software-friendly
  
  Use case:
    Mobile devices: ChaCha20 often faster
    Desktop/server: AES-GCM with hardware acceleration faster
  
  TLS cipher suite:
    TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
    
  Performance (mobile CPU without AES-NI):
    AES-128-GCM: 50 MB/s
    ChaCha20: 200 MB/s
    Winner: ChaCha20 (4x faster)
  
  Performance (server with AES-NI):
    AES-128-GCM: 1000 MB/s
    ChaCha20: 200 MB/s
    Winner: AES (5x faster)
```

### Key Exchange Algorithms

**Diffie-Hellman (DH)** - Creating a Shared Secret in Public

**The Paint Mixing Analogy** (Easiest way to understand this):

```
        Imagine Alice and Bob want a shared secret color
             but everyone is watching them!

┌─────────────────────────────────────────────────────────┐
│                                                          │
│  Step 1: Public Starting Color (everyone can see)       │
│  ─────────────────────────────────────────────────      │
│          [Yellow Paint] ← Everyone knows this            │
│                                                          │
│  Step 2: Each picks a private secret color              │
│  ──────────────────────────────────────────────────     │
│   Alice picks:        Bob picks:                        │
│   [Red Paint]         [Blue Paint]                      │
│   (keeps secret)      (keeps secret)                    │
│                                                          │
│  Step 3: Each mixes their secret with yellow            │
│  ─────────────────────────────────────────────────────  │
│   Alice mixes:        Bob mixes:                        │
│   Yellow + Red        Yellow + Blue                     │
│   = Orange            = Green                           │
│                                                          │
│  Step 4: They exchange mixed colors publicly            │
│  ─────────────────────────────────────────────────────  │
│   Alice sends Orange →                  ← Bob sends Green│
│                       (everyone can see)                │
│                                                          │
│  Step 5: Each adds their private color to received mix  │
│  ─────────────────────────────────────────────────────  │
│   Alice does:         Bob does:                         │
│   Green + Red         Orange + Blue                     │
│   = Brown!            = Brown!                          │
│                                                          │
│  Result: Both have the same secret color (Brown)        │
│          But eavesdroppers only saw Orange & Green      │
│          They can't recreate Brown!                     │
│                                                          │
└─────────────────────────────────────────────────────────┘

Why this works:
- You can't "unmix" paint (can't extract red from orange)
- Only Alice knows red, only Bob knows blue
- Both end up with the same final color
- Observer can't recreate the final color
```

**The Math Version** (For those curious):

```
Alice and Bob want to create a shared secret number:

┌─ Public Information (everyone knows) ──────────────────┐
│  Starting number (p): 23                                │
│  Base (g): 5                                            │
└─────────────────────────────────────────────────────────┘

Alice's Secret:               Bob's Secret:
  Private number: 6             Private number: 15
  Calculates: 5^6 mod 23 = 8    Calculates: 5^15 mod 23 = 19
  Sends to Bob: 8               Sends to Alice: 19

┌─ They Exchange Numbers Publicly ───────────────────────┐
│  Alice → 8 → Bob     (everyone can see: 8)             │
│  Alice ← 19 ← Bob    (everyone can see: 19)            │
└─────────────────────────────────────────────────────────┘

Alice's Calculation:          Bob's Calculation:
  Takes Bob's 19                Takes Alice's 8
  Raises to her secret 6:       Raises to his secret 15:
  19^6 mod 23 = 2              8^15 mod 23 = 2

🎉 Result: Both have the same secret number (2)
❌ Eavesdropper: Only saw 8 and 19, can't compute 2

Why? Because they don't know the private numbers (6 and 15)!
```

**Real-World TLS Usage**:

```
What TLS Actually Does:
  Instead of colors or small numbers,
  TLS uses HUGE numbers (256+ bits)
  
  Example real key size:
    115792089237316195423570985008687907853269984665640564039457584007908834671663
  
  Trying to crack this:
    Even if you tried 1 trillion combinations per second,
    it would take longer than the age of the universe!

Problem with Basic DH:
  ⚠️  If attacker steals private key later,
      they can decrypt all past conversations
  
  Solution: ECDHE (next section)
  ✓  New keys every session
  ✓  Old keys destroyed
  ✓  Past conversations stay safe
```

**ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)** - The Modern Secure Version

**What Makes ECDHE Special?** Two big improvements:

```
┌────────────────────────────────────────────────────────┐
│  Improvement #1: Elliptic Curve (More Efficient)       │
├────────────────────────────────────────────────────────┤
│                                                         │
│  Think of it like: A better lock design               │
│                                                         │
│  Old RSA Lock:                                         │
│    Key length: 3072 bits (384 bytes)                  │
│    Security level: Strong                              │
│    Speed: Slower                                       │
│                                                         │
│  Elliptic Curve Lock:                                 │
│    Key length: 256 bits (32 bytes)                    │
│    Security level: SAME strength!                     │
│    Speed: Much faster                                  │
│                                                         │
│  Result: 12x smaller keys, same security              │
│          = Faster connections                          │
│          = Less data transmitted                       │
│                                                         │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│  Improvement #2: Ephemeral (Temporary Keys)            │
├────────────────────────────────────────────────────────┤
│                                                         │
│  "Ephemeral" = Temporary, used once and destroyed      │
│                                                         │
│  How it works:                                         │
│                                                         │
│  Session 1 (Monday):                                   │
│    ┌─────────────────────────┐                        │
│    │ Generate: Key pair A    │                        │
│    │ Use: Encrypt Monday data│                        │
│    │ Destroy: Key pair A     │ ← Gone forever!        │
│    └─────────────────────────┘                        │
│                                                         │
│  Session 2 (Tuesday):                                  │
│    ┌─────────────────────────┐                        │
│    │ Generate: Key pair B    │ ← Completely new!      │
│    │ Use: Encrypt Tuesday data│                       │
│    │ Destroy: Key pair B     │ ← Gone forever!        │
│    └─────────────────────────┘                        │
│                                                         │
│  Each session = Unique keys that are destroyed after   │
│                                                         │
└────────────────────────────────────────────────────────┘
```

**Forward Secrecy Explained** (Why This Matters):

```
         Without Forward Secrecy (Bad):
┌──────────────────────────────────────────────────────┐
│                                                       │
│  Today (2025):                                       │
│    Attacker records all encrypted traffic            │
│    Can't decrypt (doesn't have the key)              │
│                                                       │
│  5 Years Later (2030):                               │
│    Server gets hacked! Master key stolen!            │
│    Attacker uses stolen key                          │
│    Decrypts ALL recorded traffic from 2025           │
│                                                       │
│  Result: 5 years of "secure" messages exposed! ❌    │
│                                                       │
└──────────────────────────────────────────────────────┘

         With Forward Secrecy (ECDHE - Good):
┌──────────────────────────────────────────────────────┐
│                                                       │
│  Today (2025):                                       │
│    Session 1: Temporary key #1                       │
│      - Used for encryption                           │
│      - Destroyed after session                       │
│    Session 2: Temporary key #2                       │
│      - Completely different from key #1              │
│      - Also destroyed after session                  │
│    (Attacker still recording everything)             │
│                                                       │
│  5 Years Later (2030):                               │
│    Server gets hacked! Master key stolen!            │
│    Attacker tries to decrypt old traffic             │
│    Problem: Temporary keys were destroyed!           │
│    Master key can't decrypt past sessions            │
│                                                       │
│  Result: Past messages stay secure! ✅               │
│                                                       │
└──────────────────────────────────────────────────────┘

Think of it like: Burning the letter after reading it
  Even if someone steals your mailbox key later,
  they can't read letters that were already burned!
```

**Real-World Impact**:

```
Scenario: Government surveillance or company breach

Without ECDHE:
  ❌ Years of "secure" communications exposed
  ❌ Passwords, credit cards, private messages revealed
  ❌ No way to protect past data

With ECDHE:
  ✅ Only current session at risk
  ✅ Past sessions permanently secure
  ✅ Limited damage from key compromise

This is why modern browsers require ECDHE!
```

ECDHE Process (simplified):

Each session:
  1. Server generates temporary key pair
  2. Client generates temporary key pair
  3. Exchange public keys
  4. Both compute shared secret
  5. Derive session keys
  6. Destroy temporary keys
  
  Next session: Completely new keys

Security:
  ✓ Forward secrecy
  ✓ Each session independent
  ✓ Compromise today ≠ compromise yesterday
```

### Hashing and MAC

**Hash Functions** - Creating Unique Digital Fingerprints

**What is a Hash?**
Think of a hash like a fingerprint for data. Just as every person has a unique fingerprint, every piece of data can be converted into a unique "fingerprint" (hash).

```
┌────────────────────────────────────────────────────────┐
│              How Hash Functions Work                    │
├────────────────────────────────────────────────────────┤
│                                                         │
│  Input (any size)                                      │
│  ─────────────                                         │
│  "Hello World"     ──┐                                 │
│  [Tiny message]      │                                 │
│                      │                                 │
│  or                  │                                 │
│                      ├──→ [Hash Function] ──→ Output   │
│  [Entire Harry       │      (SHA-256)                  │
│   Potter book]       │                                 │
│  [Huge file]       ──┘                                 │
│                                                         │
│  Output (always same size)                             │
│  ──────────────────────                                │
│  a591a6d40bf420404a011733cfb7b190d87393f0eba2e...     │
│  [Always 256 bits / 64 characters]                     │
│                                                         │
└────────────────────────────────────────────────────────┘

No matter how big the input,
the output is always the same size!
```

**SHA-256 (Secure Hash Algorithm)** - The Most Common Hash:

```
Four Magic Properties:

1️⃣  Deterministic (Same Input = Same Output)
    ────────────────────────────────────────
    Hash "Hello" → Always: 185f8db32271fe2...
    Hash "Hello" again → Same: 185f8db32271fe2...
    Hash "Hello" 1000 times → Still same!
    
    Like: Taking a photo of the same object
          Always looks identical

2️⃣  One-Way (Can't Reverse It)
    ───────────────────────────
    Easy direction:
      "password" → hash: 5e884898da280...
    
    Impossible direction:
      5e884898da280... → ??? (can't find "password")
    
    Like: Making a smoothie
          Apple + Banana → Smoothie ✓
          Smoothie → Apple + Banana? ✗ (impossible!)

3️⃣  Collision-Resistant (Unique Outputs)
    ────────────────────────────────────
    Different inputs = Different hashes
    Nearly impossible to find two different inputs
    that produce the same hash
    
    Even these tiny differences:
      "Hello"  → a591a6d40bf420...
      "hello"  → 2cf24dba5fb0a3... (totally different!)
      "Hello " → 3f0f8d76ec8e5f... (added space, different!)
    
    Odds of collision: 1 in 2^256
    (That's more than atoms in the universe!)

4️⃣  Avalanche Effect (Tiny Change = Huge Difference)
    ──────────────────────────────────────────────────
    Change one bit, entire hash changes:
    
    "Hello World"    → a591a6d40bf420404a011733cfb7b190...
    "Hello World!"   → f4bb2bba8c5e1c7c... (completely different!)
    "hello World"    → 8c01d8966e36e5c1... (completely different!)
    
    This makes tampering detectable!
```

**Real-World Example**:

```
Downloading Software:

Website says:
  "Download: program.exe"
  "SHA-256: a591a6d40bf420404a011733cfb7b190d8..."

You download program.exe:
  Your computer calculates: a591a6d40bf420404a011733cfb7b190d8...
  
Comparison:
  Website hash: a591a6d40bf420404a011733cfb7b190d8...
  Your hash:    a591a6d40bf420404a011733cfb7b190d8...
  Match! ✓ File wasn't tampered with!

If hacker modified program.exe:
  Website hash: a591a6d40bf420404a011733cfb7b190d8...
  Your hash:    7f9c3b2a8e... (different!)
  No match! ✗ Don't run this file!
```

**Uses in TLS**:
```
✓ Certificate fingerprints (verify cert identity)
✓ Message authentication (detect tampering)
✓ Digital signatures (prove authenticity)
✓ Password storage (can't reverse to get password)
```

**HMAC (Hash-based Message Authentication Code)** - Detecting Tampering

**What is HMAC?**
Think of HMAC like a tamper-evident seal on a package. If anyone opens or modifies the package, the seal breaks and you know it's been tampered with.

```
┌────────────────────────────────────────────────────────┐
│           How HMAC Works (Step by Step)                │
├────────────────────────────────────────────────────────┤
│                                                         │
│  Alice wants to send a message to Bob                  │
│  Both share a secret key: "k3yS3cr3t"                  │
│                                                         │
│  ┌──────────────────────────────────────────┐         │
│  │  Step 1: Alice Creates Message            │         │
│  └──────────────────────────────────────────┘         │
│                                                         │
│    Message: "Transfer $100 to Bob"                    │
│    Secret key: "k3yS3cr3t"                            │
│                                                         │
│  ┌──────────────────────────────────────────┐         │
│  │  Step 2: Alice Generates HMAC             │         │
│  └──────────────────────────────────────────┘         │
│                                                         │
│    Mix together:                                       │
│      Message + Secret key                              │
│        ↓                                               │
│    [HMAC Function]                                     │
│        ↓                                               │
│    HMAC: "a3c5e7f2d9b1..."                            │
│                                                         │
│    Think: Like putting a wax seal on a letter         │
│           Only someone with the secret stamp          │
│           can create a valid seal                      │
│                                                         │
│  ┌──────────────────────────────────────────┐         │
│  │  Step 3: Alice Sends Both                 │         │
│  └──────────────────────────────────────────┘         │
│                                                         │
│    Alice → Bob:                                        │
│      Package 1: "Transfer $100 to Bob"                │
│      Package 2: "a3c5e7f2d9b1..." (HMAC)              │
│                                                         │
│  ┌──────────────────────────────────────────┐         │
│  │  Step 4: Bob Verifies                     │         │
│  └──────────────────────────────────────────┘         │
│                                                         │
│    Bob receives both packages                          │
│    Bob has the same secret key: "k3yS3cr3t"          │
│                                                         │
│    Bob computes his own HMAC:                         │
│      Message + Secret key → HMAC                       │
│      "Transfer $100" + "k3yS3cr3t" → "a3c5e7f2d9b1..." │
│                                                         │
│    Bob compares:                                       │
│      Received HMAC:  "a3c5e7f2d9b1..."                │
│      Calculated HMAC: "a3c5e7f2d9b1..."                │
│      Match! ✓ Message is authentic!                   │
│                                                         │
└────────────────────────────────────────────────────────┘
```

**What If An Attacker Tampers?**

```
┌────────────────────────────────────────────────────────┐
│              Attack Scenario                            │
├────────────────────────────────────────────────────────┤
│                                                         │
│  Attacker (Eve) intercepts the message:               │
│                                                         │
│  ┌─────────────────────────────────┐                  │
│  │  Original Message                │                  │
│  ├─────────────────────────────────┤                  │
│  │  "Transfer $100 to Bob"         │                  │
│  │  HMAC: "a3c5e7f2d9b1..."        │                  │
│  └─────────────────────────────────┘                  │
│                                                         │
│  Eve tries to modify:                                  │
│    "Transfer $100" → "Transfer $100,000" 💰            │
│                                                         │
│  Problem for Eve:                                      │
│    ❌ She doesn't know the secret key "k3yS3cr3t"     │
│    ❌ She can't create a valid HMAC                    │
│    ❌ Old HMAC won't match new message                 │
│                                                         │
│  Eve sends modified message:                           │
│    "Transfer $100,000" + old HMAC                      │
│                                                         │
│  Bob verifies:                                         │
│    Calculate HMAC of "Transfer $100,000":             │
│      Result: "7f9c3b2a8e..." (different!)             │
│                                                         │
│    Compare:                                            │
│      Received HMAC:  "a3c5e7f2d9b1..."                │
│      Calculated HMAC: "7f9c3b2a8e..."                  │
│      No match! ✗ Message was tampered!                │
│                                                         │
│  Bob's action: Reject message, alert admin! 🚨         │
│                                                         │
└────────────────────────────────────────────────────────┘

Key Point: Only people with the secret key
           can create valid HMACs!
```

**Real-World Example**:

```
Online Banking:

  You: "Transfer $500 to Account #12345"
  
  Bank's server:
    1. Receives your request
    2. Calculates HMAC using shared session key
    3. Verifies HMAC matches
    4. If match → Process transfer ✓
    5. If no match → Reject (possible attack) ✗
  
  This prevents:
    ❌ Man-in-the-middle changing amount
    ❌ Changing destination account
    ❌ Replay attacks (old transactions reused)
```

---

## 3. Practical Examples

### Example 1: Modern TLS Configuration

**Best Practices Setup**:

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Certificates
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Protocol versions (TLS 1.2 and 1.3 only)
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Cipher suites (strong only)
    # TLS 1.3 ciphers (built-in, can't be changed)
    # TLS 1.2 ciphers:
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';
    
    # Let client choose (TLS 1.3 recommendation)
    ssl_prefer_server_ciphers off;
    
    # Diffie-Hellman parameters
    ssl_dhparam /etc/nginx/ssl/dhparam.pem;
    
    # Session cache
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    
    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    
    # HSTS (force HTTPS)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    
    location / {
        proxy_pass http://backend;
    }
}
```

**Generate DH Parameters**:

```bash
# Generate strong DH parameters (one-time, takes ~5 minutes)
openssl dhparam -out /etc/nginx/ssl/dhparam.pem 4096

# Or 2048-bit (faster generation, still secure)
openssl dhparam -out /etc/nginx/ssl/dhparam.pem 2048
```

### Example 2: Testing Cipher Suites

**Test TLS Configuration**:

```bash
# Install testssl.sh
git clone https://github.com/drwetter/testssl.sh.git
cd testssl.sh

# Run comprehensive test
./testssl.sh https://example.com

# Output shows:
#   - Protocol versions supported
#   - Cipher suites offered
#   - Vulnerabilities
#   - Certificate details
#   - Overall grade

# Test specific cipher
openssl s_client -connect example.com:443 -cipher 'ECDHE-RSA-AES256-GCM-SHA384'

# If connection succeeds: Cipher is supported
# If connection fails: Cipher not supported

# List all supported ciphers
nmap --script ssl-enum-ciphers -p 443 example.com
```

**SSL Labs Test**:

```
Visit: https://www.ssllabs.com/ssltest/

Enter: example.com

Results show:
  - Certificate: Valid/Invalid, expiry
  - Protocol Support: TLS 1.2, 1.3 ✓
  - Cipher Strength: Excellent/Good/Weak
  - Forward Secrecy: Yes/No
  - Overall Grade: A+ to F

Target Grade: A+ or A
```

### Example 3: Client Certificate Authentication

**Mutual TLS (mTLS)**:

```bash
# Generate Certificate Authority (CA)
openssl genrsa -out ca-key.pem 4096
openssl req -new -x509 -days 3650 -key ca-key.pem -out ca-cert.pem

# Generate server certificate (if not using Let's Encrypt)
openssl genrsa -out server-key.pem 4096
openssl req -new -key server-key.pem -out server-csr.pem
openssl x509 -req -days 365 -in server-csr.pem -CA ca-cert.pem -CAkey ca-key.pem -set_serial 01 -out server-cert.pem

# Generate client certificate
openssl genrsa -out client-key.pem 4096
openssl req -new -key client-key.pem -out client-csr.pem
openssl x509 -req -days 365 -in client-csr.pem -CA ca-cert.pem -CAkey ca-key.pem -set_serial 02 -out client-cert.pem

# Package client cert for browser (PKCS12)
openssl pkcs12 -export -out client.p12 -inkey client-key.pem -in client-cert.pem -certfile ca-cert.pem
```

**NGINX Configuration**:

```nginx
server {
    listen 443 ssl http2;
    server_name secure-api.example.com;
    
    # Server certificate
    ssl_certificate /etc/nginx/ssl/server-cert.pem;
    ssl_certificate_key /etc/nginx/ssl/server-key.pem;
    
    # Client certificate verification
    ssl_client_certificate /etc/nginx/ssl/ca-cert.pem;
    ssl_verify_client on;
    ssl_verify_depth 2;
    
    # TLS configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    location / {
        # Pass client cert info to backend
        proxy_set_header X-SSL-Client-Cert $ssl_client_cert;
        proxy_set_header X-SSL-Client-DN $ssl_client_s_dn;
        proxy_set_header X-SSL-Client-Verify $ssl_client_verify;
        
        proxy_pass http://backend;
    }
}
```

**Test Client Certificate**:

```bash
# Request with client certificate
curl --cert client-cert.pem --key client-key.pem https://secure-api.example.com

# Without certificate (should fail)
curl https://secure-api.example.com
# Error: 400 Bad Request (No required SSL certificate was sent)
```

### Example 4: TLS 1.3 with 0-RTT

**Enable 0-RTT Resumption**:

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Certificates
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # TLS 1.3 only (0-RTT requires TLS 1.3)
    ssl_protocols TLSv1.3;
    
    # Enable 0-RTT
    ssl_early_data on;
    
    # Session tickets for 0-RTT
    ssl_session_tickets on;
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    
    location / {
        # Check if request used 0-RTT
        add_header X-Early-Data $ssl_early_data always;
        
        # Protect against replay attacks
        # Only allow 0-RTT for safe methods
        if ($ssl_early_data = "1") {
            # Reject if not GET/HEAD
            if ($request_method !~ ^(GET|HEAD)$) {
                return 425;  # Too Early
            }
        }
        
        proxy_pass http://backend;
    }
}
```

**Test 0-RTT**:

```bash
# First connection (full handshake)
curl -v https://example.com 2>&1 | grep "SSL connection"
# Takes ~100ms

# Second connection (0-RTT)
curl -v --tlsv1.3 --tls-max 1.3 https://example.com 2>&1 | grep "Early data"
# Takes ~0ms handshake
```

### Example 5: Cipher Suite Prioritization

**Performance vs Security Balance**:

```nginx
# Configuration 1: Maximum Security
server {
    listen 443 ssl http2;
    server_name ultra-secure.example.com;
    
    ssl_protocols TLSv1.3;  # TLS 1.3 only
    
    # TLS 1.3 uses these by default (can't change):
    #   TLS_AES_256_GCM_SHA384 (strongest)
    #   TLS_CHACHA20_POLY1305_SHA256
    #   TLS_AES_128_GCM_SHA256
    
    ssl_prefer_server_ciphers off;
    
    # No compromise on security
}

# Configuration 2: Balanced (Recommended)
server {
    listen 443 ssl http2;
    server_name balanced.example.com;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Prefer strong ciphers, allow older clients
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    
    ssl_prefer_server_ciphers off;
}

# Configuration 3: Maximum Compatibility (Not Recommended)
server {
    listen 443 ssl http2;
    server_name compatible.example.com;
    
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;  # Old protocols
    
    ssl_ciphers 'HIGH:!aNULL:!MD5';  # Broader cipher support
    
    # Warning: Vulnerable to older protocol attacks
}
```

### Example 6: Certificate Pinning

**Public Key Pinning (HPKP - Deprecated)**:

```nginx
# WARNING: HPKP is deprecated and dangerous
# Do NOT use in production
# Included for educational purposes only

server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Extract public key hash
    # openssl x509 -in cert.pem -pubkey -noout | \
    # openssl pkey -pubin -outform der | \
    # openssl dgst -sha256 -binary | \
    # base64
    
    # HPKP header (DEPRECATED - don't use)
    # add_header Public-Key-Pins 'pin-sha256="base64+primary+key"; pin-sha256="base64+backup+key"; max-age=5184000; includeSubDomains';
    
    # Modern alternative: Certificate Transparency
    ssl_ct on;
    ssl_ct_static_scts /etc/nginx/ssl/scts;
}
```

**Certificate Transparency (Modern Approach)**:

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Certificate Transparency (if module available)
    # ssl_ct on;
    
    # Expect-CT header (monitor mode)
    add_header Expect-CT "max-age=86400, report-uri=https://example.com/ct-report" always;
    
    # Note: Most modern browsers enforce CT automatically
}
```

---

## 4. Trade-offs & Pitfalls

### Security vs Compatibility

**Protocol Trade-offs**:

```
TLS 1.3 Only:
  Pros:
    ✓ Fastest (1-RTT handshake)
    ✓ 0-RTT resumption
    ✓ Most secure
    ✓ Removed weak algorithms
  
  Cons:
    ✗ Blocks: Old Android (<7.0)
    ✗ Blocks: Old iOS (<12.2)
    ✗ Blocks: Internet Explorer 11
    ✗ Blocks: Older enterprise clients
  
  Compatibility: ~95% of users
  Use: Modern applications

TLS 1.2 + 1.3:
  Pros:
    ✓ Good security
    ✓ Wide compatibility
    ✓ Covers 99%+ users
  
  Cons:
    ✗ Slightly slower (2-RTT for TLS 1.2 clients)
  
  Compatibility: ~99% of users
  Use: Recommended for production

TLS 1.0 + 1.1 + 1.2 + 1.3:
  Pros:
    ✓ Maximum compatibility
  
  Cons:
    ✗ Vulnerable to BEAST, POODLE
    ✗ Weak ciphers enabled
    ✗ Failed PCI DSS compliance
  
  Compatibility: 99.9% of users
  Use: Never (security risk)
```

### Performance Impact

**Encryption Overhead**:

```
Baseline (HTTP, no encryption):
  Requests/sec: 100,000
  Latency: 1 ms
  CPU: 20%

HTTPS (TLS 1.2):
  Requests/sec: 85,000 (15% reduction)
  Latency: 2 ms (+1 ms for encryption/decryption)
  CPU: 30% (+10% for crypto)
  
  First request: +100 ms (handshake)
  Subsequent: +1 ms (encryption only)

HTTPS (TLS 1.3):
  Requests/sec: 90,000 (10% reduction)
  Latency: 1.5 ms (+0.5 ms)
  CPU: 25% (+5%)
  
  First request: +50 ms (handshake)
  Subsequent: +0.5 ms

Hardware Acceleration (AES-NI):
  Requests/sec: 98,000 (2% reduction)
  Latency: 1.2 ms (+0.2 ms)
  CPU: 22% (+2%)
  
  Result: Modern CPUs make encryption nearly free

Mitigation:
  ✓ Enable HTTP/2 (multiplexing)
  ✓ Session resumption
  ✓ OCSP stapling
  ✓ Use AES-NI capable hardware
  ✓ TLS 1.3 (faster handshake)
```

### Configuration Mistakes

**Common Errors**:

```
Error 1: Weak Ciphers
  ssl_ciphers 'ALL';  ✗
  
  Enables: RC4, 3DES, MD5
  Result: Vulnerable to attacks
  
  Fix: Use specific strong ciphers
  ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:...';  ✓

Error 2: Old Protocols
  ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;  ✗
  
  Vulnerable: POODLE, BEAST
  Result: Failed security audits
  
  Fix: TLS 1.2 and 1.3 only
  ssl_protocols TLSv1.2 TLSv1.3;  ✓

Error 3: Missing Forward Secrecy
  ssl_ciphers 'AES256-SHA';  ✗
  
  No ECDHE: No forward secrecy
  Result: Past traffic compromised if key stolen
  
  Fix: Require ECDHE
  ssl_ciphers 'ECDHE-RSA-AES256-GCM-SHA384';  ✓

Error 4: No Session Cache
  # Missing ssl_session_cache
  
  Result: Every request full handshake
  Performance: Very slow
  
  Fix: Enable session cache
  ssl_session_cache shared:SSL:50m;  ✓

Error 5: Expired Certificate
  # Certificate expired yesterday
  
  User sees: "Your connection is not private"
  Result: 70%+ users leave
  
  Fix: Auto-renewal (certbot)
  0 0 * * * certbot renew --quiet
```

---

## 5. Mental Models

### The Sealed Letter Analogy

**Encryption = Sealed Envelope**

```
Sending a Secret Message:

Without Encryption (Postcard):
  Writer: Writes on postcard
  Message: "The treasure is at coordinates 123,456"
  
  Mail carrier: Reads it
  Postal worker: Reads it
  Neighbors: Reads it
  
  Everyone knows: Where the treasure is
  Security: Zero

With Encryption (Sealed Envelope):
  Writer: Writes message
  Puts in envelope: Seals it
  Message: [cannot be read without opening]
  
  Mail carrier: Sees sealed envelope
  Postal worker: Sees sealed envelope
  Neighbors: Sees sealed envelope
  
  Recipient: Opens envelope, reads message
  Only recipient knows: Treasure location
  Security: High

TLS Equivalent:
  HTTP: Postcard (everyone can read)
  HTTPS: Sealed envelope (only endpoints)
```

**Forward Secrecy = Disappearing Ink**

```
Regular Encryption (RSA):
  Message sealed: With master key
  
  Today: Attacker records encrypted letters
  Can't open: Don't have key
  
  5 Years Later: Key stolen
  Attacker: Opens all recorded letters
  Result: 5 years of secrets compromised

Forward Secrecy (ECDHE):
  Each letter: Unique seal
  Seal disappears: After letter opened
  
  Today: Attacker records encrypted letters
  Can't open: Don't have keys
  
  5 Years Later: Master key stolen
  Attacker tries: To open recorded letters
  Problem: Unique seals already disappeared
  Result: Past letters remain secret

TLS Equivalent:
  RSA: One master key for all sessions
  ECDHE: Unique key per session, destroyed after
```

### The Passport Analogy

**Certificate = Passport**

```
Entering a Country:

Traveler: "I'm John Smith from USA"
Border agent: "Prove it"

Traveler shows: Passport
  Photo: Matches face ✓
  Name: John Smith ✓
  Country: USA ✓
  Issued by: US Government ✓
  Not expired: Valid until 2030 ✓
  Hologram/seal: Authentic ✓

Border agent: "Identity confirmed, welcome"

Website SSL Certificate:
  Website: "I'm example.com"
  Browser: "Prove it"
  
  Website shows: Certificate
    Domain: example.com ✓
    Issued to: Example Corp ✓
    Issued by: Let's Encrypt (trusted CA) ✓
    Not expired: Valid until May 2025 ✓
    Digital signature: Verified ✓
  
  Browser: "Identity confirmed, secure connection"

Fake Passport (Self-Signed Certificate):
  Traveler: Shows fake passport
  Border agent: "This isn't issued by a recognized authority"
  Result: Denied entry
  
  Website: Shows self-signed certificate
  Browser: "This isn't signed by a trusted CA"
  User sees: "Your connection is not private"
  Result: User warned, leaves site
```

---

## 6. Key Takeaways

### Essential TLS Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Certificate
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Protocols (TLS 1.2 and 1.3 only)
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Ciphers (strong, forward secrecy)
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers off;
    
    # DH parameters
    ssl_dhparam /etc/nginx/ssl/dhparam.pem;
    
    # Session optimization
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    
    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 valid=300s;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}
```

### Security Checklist

```
☑ TLS 1.2 and 1.3 only (disable older)
☑ Strong cipher suites (ECDHE, GCM/POLY1305)
☑ Forward secrecy (ECDHE required)
☑ Valid certificate (not expired)
☑ DH parameters (4096-bit)
☑ Session cache enabled
☑ OCSP stapling enabled
☑ HSTS header
☑ Redirect HTTP to HTTPS
☑ No weak ciphers (RC4, 3DES, MD5)
☑ Regular certificate renewal
☑ SSL Labs grade A or A+
```

### Cipher Suite Recommendations

```
Best (Use These):
  TLS_AES_256_GCM_SHA384
  TLS_CHACHA20_POLY1305_SHA256
  TLS_AES_128_GCM_SHA256
  ECDHE-ECDSA-AES256-GCM-SHA384
  ECDHE-RSA-AES256-GCM-SHA384
  ECDHE-RSA-CHACHA20-POLY1305

Avoid:
  AES-CBC (old, BEAST vulnerable)
  RC4 (broken)
  3DES (weak, slow)
  MD5 (broken)
  Anything without ECDHE (no forward secrecy)
```

### Testing Commands

```bash
# Test TLS configuration
testssl.sh https://example.com

# Test specific protocol
openssl s_client -connect example.com:443 -tls1_3

# Check certificate expiry
echo | openssl s_client -connect example.com:443 2>/dev/null | \
  openssl x509 -noout -dates

# List supported ciphers
nmap --script ssl-enum-ciphers -p 443 example.com

# SSL Labs online test
# https://www.ssllabs.com/ssltest/analyze.html?d=example.com
```

### Common Mistakes

```
❌ Enabling old protocols (SSLv3, TLS 1.0, 1.1)
❌ Using weak ciphers (RC4, 3DES)
❌ No forward secrecy (missing ECDHE)
❌ Certificate expired
❌ Self-signed certificates in production
❌ No HSTS header
❌ Not redirecting HTTP to HTTPS
❌ Missing OCSP stapling
❌ No session cache (slow handshakes)
❌ Using 'ALL' or 'HIGH:!aNULL' cipher strings (too permissive)
```

### Performance Optimization

```nginx
# Session cache (reuse connections)
ssl_session_cache shared:SSL:50m;
ssl_session_timeout 1d;

# OCSP stapling (no CRL lookup delay)
ssl_stapling on;
ssl_stapling_verify on;

# HTTP/2 (multiplexing)
listen 443 ssl http2;

# TLS 1.3 (faster handshake)
ssl_protocols TLSv1.2 TLSv1.3;

# 0-RTT resumption (instant reconnect)
ssl_early_data on;  # Use with caution

# Hardware acceleration (if available)
# Automatic with AES-NI CPUs
```

**Modern TLS requires TLS 1.2/1.3, strong ciphers with forward secrecy (ECDHE), and proper session management. Use Let's Encrypt for certificates, enable OCSP stapling, and test with SSL Labs. The security benefits far outweigh the minimal performance overhead with proper configuration.**
