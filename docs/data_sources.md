# Data Sources Documentation

## Real-Time Sources

### 1. POS (Point-of-Sale) System
**Purpose:** In-store card transactions  
**Volume:** Part of 1-2M events/day  
**Format:** JSON  
**Latency:** Sub-second required

**Key Data Fields:**
- `transaction_id` - Unique identifier
- `merchant_id` - Store/terminal ID
- `card_number` - PAN (encrypted)
- `cvv` - CVV (encrypted, never stored)
- `amount` - Transaction amount
- `currency` - Currency code
- `timestamp` - Transaction time
- `location` - Geo-coordinates
- `device_id` - Terminal fingerprint

**Fraud Indicators:**
- Unusual location for cardholder
- High-velocity transactions
- Round-dollar amounts
- Card-not-present flags

---

### 2. Payment APIs
**Purpose:** Real-time credit/debit card, wallet, and P2P transactions  
**Format:** JSON  
**Latency:** Millisecond scoring required

**Key Data Fields:**
- `transaction_id`
- `payment_method` - Card/Wallet/P2P
- `sender_id` / `receiver_id`
- `amount`
- `ip_address` - User IP
- `user_agent` - Browser/device info
- `session_id` - User session
- `timestamp`

**Fraud Indicators:**
- IP geolocation mismatch
- Unusual transaction patterns
- Velocity checks (multiple transactions in short time)
- Known fraudulent IP ranges

---

### 3. Mobile App
**Purpose:** Transactions via iOS/Android apps  
**Format:** JSON  
**Latency:** Sub-second

**Key Data Fields:**
- `user_id`
- `device_id` - Device fingerprint
- `app_version`
- `os_version`
- `biometric_auth` - Face ID, Touch ID
- `location` - GPS coordinates
- `transaction_data`

**Fraud Indicators:**
- Device change
- Location anomalies
- Biometric failures
- App version mismatches

---

### 4. E-commerce Merchant
**Purpose:** Web/app/gateway transactions  
**Format:** JSON  
**Latency:** Sub-second

**Key Data Fields:**
- `order_id`
- `customer_id`
- `shipping_address`
- `billing_address`
- `email`
- `phone`
- `cart_value`
- `payment_method`

**Fraud Indicators:**
- Shipping vs billing address mismatch
- New customer with high-value order
- Disposable email addresses
- Unusual cart patterns

---

### 5. Partner APIs
**Purpose:** External integrations (banking, AML, identity verification)  
**Format:** JSON  
**Latency:** Sub-second

**Data Types:**
- **Banking Partners:** Account verification, balance checks
- **AML Databases:** Watchlist screening, sanctions lists
- **Identity Verification:** KYC data, document verification
- **Payment Networks:** Visa/Mastercard fraud alerts

---

## Feature Engineering for ML

### Real-time Features
- **Velocity Features:**
  - Transactions in last 1 min, 5 min, 1 hour
  - Amount spent in last 24 hours
  
- **Behavioral Features:**
  - Time since last transaction
  - Deviation from typical transaction amount
  - Deviation from typical merchant category
  
- **Device Features:**
  - Device fingerprint match
  - IP address reputation score
  - Geo-location consistency

### Historical Features (from Data Lake)
- User transaction history (30/60/90 days)
- Merchant fraud rate
- Card issuer fraud patterns

---

## Data Quality & Validation

### Required Validations:
- [ ] All transactions have unique IDs
- [ ] Timestamps are in UTC
- [ ] Amounts are positive numbers
- [ ] Required fields are not null
- [ ] PAN/CVV are encrypted

### Error Handling:
- [ ] Malformed JSON → Dead letter queue
- [ ] Missing required fields → Alert + reject
- [ ] Duplicate transaction IDs → Deduplication logic

---

## PII & Compliance

### PCI DSS Requirements:
- **PAN (Primary Account Number):** Encrypt at rest, tokenize for analytics
- **CVV:** Never store, only use for real-time validation
- **Cardholder Name:** Mask in logs and analytics

### GDPR Requirements:
- **Email/Phone:** Hash for analytics, support deletion requests
- **IP Address:** Considered PII, mask after 90 days
- **Location Data:** Anonymize for long-term storage

### AML Requirements:
- **Transaction Monitoring:** Flag high-value or suspicious patterns
- **Watchlist Screening:** Check against OFAC, UN sanctions lists
- **Reporting:** Generate SARs (Suspicious Activity Reports)
