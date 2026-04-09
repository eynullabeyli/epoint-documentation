# Epoint.az — Payment Gateway Integration Documentation

**Version:** 1.0.3  
**Platform:** [https://epoint.az](https://epoint.az)

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Getting Started](#2-getting-started)
- [3. Authentication & Signature](#3-authentication--signature)
- [4. Payment Flow](#4-payment-flow)
- [5. API Reference](#5-api-reference)
  - [5.1 Create Payment Order](#51-create-payment-order)
  - [5.2 Checkout (Form Redirect)](#52-checkout-form-redirect)
  - [5.3 Callback (Server-to-Server Notification)](#53-callback-server-to-server-notification)
  - [5.4 Get Payment Status](#54-get-payment-status)
  - [5.5 Refund](#55-refund)
  - [5.6 Reverse (Cancel / Void)](#56-reverse-cancel--void)
  - [5.7 Save Card (Tokenization)](#57-save-card-tokenization)
  - [5.8 Pay with Saved Card](#58-pay-with-saved-card)
  - [5.9 Save Card with First Payment](#59-save-card-with-first-payment)
  - [5.10 Disbursement (Payout to Card)](#510-disbursement-payout-to-card)
  - [5.11 Pre-Authorization](#511-pre-authorization)
  - [5.12 Complete Pre-Authorization](#512-complete-pre-authorization)
  - [5.13 Split Payments](#513-split-payments)
  - [5.14 Apple Pay & Google Pay (Token Widget)](#514-apple-pay--google-pay-token-widget)
  - [5.15 Google Pay (Mobile Native)](#515-google-pay-mobile-native)
  - [5.16 Wallet Payments](#516-wallet-payments)
  - [5.17 Invoices](#517-invoices)
  - [5.18 Heartbeat](#518-heartbeat)
- [6. Payment Statuses](#6-payment-statuses)
- [7. Bank Response Codes](#7-bank-response-codes)
- [8. Code Examples](#8-code-examples)

---

## 1. Overview

Epoint is an electronic payment platform based in Azerbaijan that provides online payment acceptance for websites and applications. It acts as an intermediary between your application and the acquiring bank, offering:

- Standard card payments via hosted payment page (HPP)
- Card tokenization (save card for recurring/one-click payments)
- Refunds and reversals
- Pre-authorization and capture
- Split payments between multiple merchants
- Apple Pay and Google Pay via embeddable widget
- Digital wallet payments (M10, BirBank, etc.)
- Invoice creation and management
- Disbursement / payout to saved cards

**Base URL:** `https://epoint.az/api/1/`

---

## 2. Getting Started

### Merchant Registration

1. Register on the Epoint platform at [epoint.az](https://epoint.az)
2. Provide the following URLs during setup:
   - `success_url` — Page the user is redirected to after a successful payment
   - `error_url` — Page the user is redirected to after a failed payment
   - `result_url` — Server-to-server callback URL where Epoint sends payment results
3. After verification, you receive:
   - **`public_key`** — Your merchant identifier in the Epoint system (e.g., `i000000001`)
   - **`private_key`** — Secret key used for signing API requests (never expose this to the client)

### Environment

| Environment | Base URL |
|-------------|----------|
| Production  | `https://epoint.az` |
| Test/Sandbox | Provided by Epoint upon request |

---

## 3. Authentication & Signature

All Epoint API requests use **signature-based authentication**. There are no API key headers — every request sends two form-encoded parameters:

| Parameter | Description |
|-----------|-------------|
| `data` | Base64-encoded JSON payload |
| `signature` | HMAC-like signature for integrity verification |

### Step 1: Prepare the JSON Payload

Create a JSON object with the required parameters for the specific API endpoint.

```json
{
  "public_key": "i000000001",
  "amount": "30.75",
  "currency": "AZN",
  "description": "Test payment",
  "order_id": "ORD-123456"
}
```

### Step 2: Base64-Encode the Payload

```
data = base64_encode(json_string)
```

Example result:
```
eyJwdWJsaWNfa2V5IjoiaTAwMDAwMDAwMSIsImFtb3VudCI6IjMwLjc1IiwiY3VycmVuY3kiOiJBWk4iLCJkZXNjcmlwdGlvbiI6InRlc3QgcGF5bWVudCIsIm9yZGVyX2lkIjoiMSJ9
```

### Step 3: Generate the Signature

Concatenate: `private_key + data + private_key`, then SHA-1 hash it (raw binary), then Base64-encode:

```
signature_string = private_key + data + private_key
signature = base64_encode(sha1_raw(signature_string))
```

> **Important:** The `sha1` function must return **raw binary output** (20 bytes), not a hex string. The raw bytes are then Base64-encoded.

### Worked Example

Given:
- `private_key` = `d3hjsl38sd8kdfhbcea0be04eafde9e8e2bad2fb092d`
- `json_string` = `{"public_key":"i000000001","amount":"30.75","currency":"AZN","description":"test payment","order_id":"1"}`

**Step 1 — Base64-encode the JSON:**

```
data = eyJwdWJsaWNfa2V5IjoiaTAwMDAwMDAwMSIsImFtb3VudCI6IjMwLjc1IiwiY3VycmVuY3kiOiJBWk4iLCJkZXNjcmlwdGlvbiI6InRlc3QgcGF5bWVudCIsIm9yZGVyX2lkIjoiMSJ9
```

**Step 2 — Concatenate for signing:**

```
sgn_string = d3hjsl38sd8kdfhbcea0be04eafde9e8e2bad2fb092d + eyJwdWJsaWNfa2V5IjoiaTAwMDAwMDAwMSIsImFtb3VudCI6IjMwLjc1IiwiY3VycmVuY3kiOiJBWk4iLCJkZXNjcmlwdGlvbiI6InRlc3QgcGF5bWVudCIsIm9yZGVyX2lkIjoiMSJ9 + d3hjsl38sd8kdfhbcea0be04eafde9e8e2bad2fb092d
```

**Step 3 — SHA-1 hash (raw) then Base64-encode:**

```
signature = a76GNudqblZtV8qF199hctA+cG0=
```

### Pseudocode

```
json_string = JSON.stringify(payload)
data = Base64.encode(json_string)
signature = Base64.encode(SHA1.digest(private_key + data + private_key))
```

### Signature Verification (for Callbacks)

When receiving callbacks from Epoint, verify the signature:

1. Take the `data` parameter from the callback
2. Generate: `expected_signature = base64_encode(sha1_raw(private_key + data + private_key))`
3. Compare `expected_signature` with the received `signature`
4. If they match, the callback is authentic and unmodified
5. Decode the data: `result = JSON.parse(base64_decode(data))`

---

## 4. Payment Flow

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client   │     │ Your App │     │  Epoint  │     │   Bank   │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │  1. Start       │               │                 │
     │  payment        │               │                 │
     │────────────────>│               │                 │
     │                 │ 2. POST       │                 │
     │                 │ /api/1/request│                 │
     │                 │──────────────>│                 │
     │                 │               │ 3. Initiate     │
     │                 │               │ payment         │
     │                 │               │────────────────>│
     │                 │               │                 │
     │                 │               │<────────────────│
     │                 │<──────────────│                 │
     │                 │ redirect_url  │                 │
     │<────────────────│               │                 │
     │ 4. Redirect to  │               │                 │
     │ payment page    │               │                 │
     │─────────────────────────────────>                 │
     │                 │               │                 │
     │ 5. Enter card   │               │                 │
     │ details         │               │                 │
     │────────────────────────────────────────────────── >│
     │                 │               │                 │
     │                 │               │<────────────────│
     │                 │               │ 6. Bank result  │
     │<────────────────────────────────│                 │
     │ 7. Redirect to  │               │                 │
     │ success/error   │               │                 │
     │                 │               │                 │
     │                 │<──────────────│                 │
     │                 │ 8. POST to    │                 │
     │                 │ result_url    │                 │
     │                 │ (callback)    │                 │
```

### Flow Steps

1. Customer initiates payment on your application
2. Your server sends a `POST` request to `https://epoint.az/api/1/request` with `data` and `signature`
3. Epoint initiates the payment with the acquiring bank
4. Epoint returns a `redirect_url` — redirect the customer to this URL
5. Customer enters card details on the Epoint-hosted payment page
6. Bank processes the payment and returns the result to Epoint
7. Customer is redirected to your `success_redirect_url` or `error_redirect_url`
8. Epoint sends a server-to-server `POST` callback to your `result_url` with payment details

> **Important:** Always rely on the server-to-server callback (`result_url`) for order fulfillment, not the client redirect, as the client may close the browser before being redirected.

---

## 5. API Reference

All endpoints accept `POST` requests with `Content-Type: application/x-www-form-urlencoded` containing `data` and `signature` parameters (unless otherwise noted).

---

### 5.1 Create Payment Order

**Endpoint:** `POST https://epoint.az/api/1/request`

Creates a new payment order and returns a URL to redirect the customer to the hosted payment page.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier. Example: `i000000001` |
| `amount` | Yes | Number | Payment amount. Example: `100`, `20.50` |
| `currency` | Yes | String | Payment currency. Value: `AZN` |
| `language` | Yes | String | Payment page display language: `az`, `en`, `ru` |
| `order_id` | Yes | String | Unique order/transaction ID in your system. Max 255 characters |
| `description` | No | String | Payment description. Max 1000 characters |
| `is_installment` | No | Number | `1` for installment payment, `0` for standard |
| `success_redirect_url` | No | String | Override redirect URL for successful payment |
| `error_redirect_url` | No | String | Override redirect URL for failed payment |
| `other_attr` | No | Array | Additional payment options |

#### Response

```json
{
  "status": "success",
  "transaction": "tw0000000101",
  "redirect_url": "https://epoint.az/checkout?transaction=tw0000000101"
}
```

| Field | Description |
|-------|-------------|
| `status` | `success` or `error` |
| `transaction` | Epoint transaction ID |
| `redirect_url` | URL to redirect the customer to the payment page |

#### Error Response

```json
{
  "status": "error",
  "message": "Description of the error"
}
```

---

### 5.2 Checkout (Form Redirect)

**Endpoint:** `POST https://epoint.az/api/1/checkout`

Alternative to the API request — submit an HTML form that redirects the user directly to the payment page.

```html
<form method="POST" action="https://epoint.az/api/1/checkout" accept-charset="utf-8">
    <input type="hidden" name="data" value="BASE64_ENCODED_JSON" />
    <input type="hidden" name="signature" value="GENERATED_SIGNATURE" />
    <input type="image" src="https://epoint.az/images/wpb_ru.svg" />
</form>
```

The JSON payload uses the same parameters as [5.1 Create Payment Order](#51-create-payment-order).

---

### 5.3 Callback (Server-to-Server Notification)

After a transaction is processed, Epoint sends a `POST` request to your registered `result_url` with `data` and `signature` parameters.

#### Verification

1. Generate signature on your side: `base64_encode(sha1_raw(private_key + data + private_key))`
2. Compare with received `signature` — if equal, the callback is authentic
3. Decode: `result = JSON.parse(base64_decode(data))`

#### Callback Data Fields

| Parameter | Description |
|-----------|-------------|
| `order_id` | Your unique transaction ID |
| `status` | `success` or `failed` |
| `code` | Bank response code (see [Section 7](#7-bank-response-codes)) |
| `message` | Status message |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank's transaction reference |
| `bank_response` | Bank's response description |
| `operation_code` | `001` = card registration, `100` = payment |
| `rrn` | Retrieval Reference Number (only for successful transactions) |
| `card_name` | Cardholder name as entered on the payment page |
| `card_mask` | Masked card number, format: `123456******1234` |
| `amount` | Payment amount |
| `other_attr` | Additional parameters (if sent in the request) |

---

### 5.4 Get Payment Status

**Endpoint:** `POST https://epoint.az/api/1/get-status`

Check the current status of a transaction.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `transaction` | Yes | String | Epoint transaction ID (e.g., `tw0000000101`) |

#### Example Payload

```json
{
  "public_key": "i000000001",
  "transaction": "tw0000000101"
}
```

#### Response

| Parameter | Description |
|-----------|-------------|
| `status` | Payment status (see [Section 6](#6-payment-statuses)) |
| `code` | Bank response code |
| `message` | Status message |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank's transaction reference |
| `bank_response` | Bank's response description |
| `operation_code` | `001` = card registration, `100` = payment |
| `rrn` | Retrieval Reference Number (only for successful transactions) |
| `card_name` | Cardholder name |
| `card_mask` | Masked card number: `123456******1234` |
| `amount` | Payment amount |
| `other_attr` | Additional parameters |

---

### 5.5 Refund

**Endpoint:** `POST https://epoint.az/api/1/refund`

Refund a completed transaction. Supports both full and partial refunds. Use this for returning money to the customer after a successful payment has been settled.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `transaction` | Yes | String | Epoint transaction ID to refund |
| `amount` | Yes | Number | Refund amount (can be less than original for partial refund) |
| `currency` | Yes | String | Currency: `AZN` |

#### Response

```json
{
  "status": "success",
  "message": ""
}
```

| Field | Description |
|-------|-------------|
| `status` | `success` or `failed` |
| `message` | Error/status message |

---

### 5.6 Reverse (Cancel / Void)

**Endpoint:** `POST https://epoint.az/api/1/reverse`

Cancel (void) a transaction. Typically used for same-day cancellations before settlement. Supports both full and partial amounts.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `transaction` | Yes | String | Epoint transaction ID to reverse |
| `amount` | No | Number | Amount to reverse (for partial cancellation). Omit for full reversal |
| `currency` | Yes | String | Currency: `AZN` |

#### Response

```json
{
  "status": "success",
  "message": ""
}
```

| Field | Description |
|-------|-------------|
| `status` | `success` or `failed` |
| `message` | Error message (if failed) |

---

### 5.7 Save Card (Tokenization)

**Endpoint:** `POST https://epoint.az/api/1/card-registration`

Register a card for future payments without charging. Returns a `card_id` token for subsequent payments.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `refund` | No | Number | `0` = debit card (default), `1` = payout card |
| `description` | No | String | Description. Max 1000 characters |
| `success_redirect_url` | No | String | Custom success redirect URL |
| `error_redirect_url` | No | String | Custom error redirect URL |

#### Response

```json
{
  "status": "success",
  "redirect_url": "https://epoint.az/...",
  "card_id": "crd_unique_identifier"
}
```

The user is redirected to `redirect_url` to enter card details. After completion:
- User is redirected to `success_url` or `error_url`
- A callback is sent to `result_url`

#### Callback Data Fields

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `code` | `000` = successful, `500` = error |
| `message` | Status message |
| `card_id` | Unique card token for future payments |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `operation_code` | `001` = card registration |
| `rrn` | Retrieval Reference Number |
| `card_name` | Cardholder name |
| `card_mask` | Masked card: `123456******1234` |

---

### 5.8 Pay with Saved Card

**Endpoint:** `POST https://epoint.az/api/1/execute-pay`

Charge a previously saved card using its `card_id`. No user interaction required.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `card_id` | Yes | String | Card token from card registration |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `amount` | Yes | Number | Payment amount |
| `currency` | Yes | String | Currency: `AZN` |
| `description` | No | String | Description. Max 1000 characters |

#### Response

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `rrn` | Retrieval Reference Number |
| `card_name` | Cardholder name |
| `card_mask` | Masked card: `123456******1234` |
| `amount` | Payment amount |
| `message` | Error message (if failed) |

---

### 5.9 Save Card with First Payment

**Endpoint:** `POST https://epoint.az/api/1/card-registration-with-pay`

Register a card and charge a payment simultaneously. The user enters card details once and is charged immediately, with the card saved for future use.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `amount` | Yes | Number | Payment amount |
| `currency` | Yes | String | Currency: `AZN` |
| `description` | No | String | Description. Max 1000 characters |
| `success_redirect_url` | No | String | Custom success redirect URL |
| `error_redirect_url` | No | String | Custom error redirect URL |

#### Response

```json
{
  "status": "success",
  "transaction": "tw0000000101",
  "redirect_url": "https://epoint.az/...",
  "card_id": "crd_unique_identifier"
}
```

#### Callback Data Fields

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `code` | `000` = successful |
| `card_id` | Unique card token for future payments |
| `order_id` | Your order ID |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `operation_code` | `200` = card registration with first payment |
| `rrn` | Retrieval Reference Number |
| `card_mask` | Masked card: `123456******1234` |
| `card_name` | Cardholder name |
| `amount` | Payment amount |
| `other_attr` | Additional parameters |

---

### 5.10 Disbursement (Payout to Card)

**Endpoint:** `POST https://epoint.az/api/1/refund-request`

Send funds to a previously saved payout card (registered with `refund: 1`).

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `card_id` | Yes | String | Payout card token |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `amount` | Yes | Number | Disbursement amount |
| `currency` | Yes | String | Currency: `AZN` |
| `description` | No | String | Description. Max 1000 characters |

#### Response

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `rrn` | Retrieval Reference Number |
| `card_mask` | Masked card: `123456******1234` |
| `card_name` | Cardholder name |
| `amount` | Disbursement amount |
| `message` | Error message (if failed) |

---

### 5.11 Pre-Authorization

**Endpoint:** `POST https://epoint.az/api/1/pre-auth-request`

Hold (block) funds on the customer's card without capturing. The amount is reserved but not charged until you complete the pre-authorization.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `amount` | Yes | Number | Amount to hold |
| `currency` | Yes | String | Currency: `AZN` |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `description` | No | String | Description. Max 1000 characters |
| `success_redirect_url` | No | String | Custom success redirect URL |
| `error_redirect_url` | No | String | Custom error redirect URL |
| `other_attr` | No | Array | Additional parameters |

#### Response

```json
{
  "status": "success",
  "transaction": "te001111111",
  "redirect_url": "https://epoint.az/..."
}
```

The customer is redirected to the payment page. After entering card details, Epoint holds the funds and sends a callback to `result_url` with payment details and the transaction status.

#### Callback Data Fields

Same as standard payment callback (see [5.3 Callback](#53-callback-server-to-server-notification)).

---

### 5.12 Complete Pre-Authorization

**Endpoint:** `POST https://epoint.az/api/1/pre-auth-complete`

Capture (complete) a previously pre-authorized payment. You can capture the full or partial amount.

> **Important:** If you do not complete the pre-authorization, the held funds will not be added to your Epoint balance. Uncompleted pre-authorizations appear as pending in the business panel and will eventually be released back to the customer.

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `amount` | Yes | Number | Amount to capture (can be ≤ pre-authorized amount) |
| `transaction` | Yes | String | Epoint transaction ID from the pre-auth (e.g., `te001111111`) |

#### Response

```json
{
  "status": "success"
}
```

| Field | Description |
|-------|-------------|
| `status` | `success` or `error` |
| `message` | Error message (if failed) |

---

### 5.13 Split Payments

Split payments allow you to divide a single payment between two merchants.

#### 5.13.1 Create Split Payment

**Endpoint:** `POST https://epoint.az/api/1/split-request`

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Primary merchant identifier |
| `amount` | Yes | Number | Total payment amount |
| `split_user` | Yes | String | Secondary merchant ID in Epoint |
| `split_amount` | Yes | Number | Amount for the secondary merchant |
| `currency` | Yes | String | Currency: `AZN` |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `description` | No | String | Description. Max 1000 characters |
| `success_redirect_url` | No | String | Custom success redirect URL |
| `error_redirect_url` | No | String | Custom error redirect URL |
| `other_attr` | No | Array | Additional parameters |

> The primary merchant receives `amount - split_amount`. The secondary merchant receives `split_amount`.

#### Response

```json
{
  "status": "success",
  "transaction": "tw0000000101",
  "redirect_url": "https://epoint.az/..."
}
```

#### Callback Data Fields

Same as standard callback, plus:

| Parameter | Description |
|-----------|-------------|
| `split_amount` | Amount paid to the secondary merchant |

#### 5.13.2 Split Payment with Saved Card

**Endpoint:** `POST https://epoint.az/api/1/split-execute-pay`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Primary merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `card_id` | Yes | String | Saved card token |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `amount` | Yes | Number | Total payment amount |
| `split_user` | Yes | String | Secondary merchant ID |
| `split_amount` | Yes | Number | Amount for the secondary merchant |
| `currency` | Yes | String | Currency: `AZN` |
| `description` | No | String | Description. Max 1000 characters |

#### Response

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `rrn` | Retrieval Reference Number |
| `card_mask` | Masked card: `123456******1234` |
| `card_name` | Cardholder name |
| `amount` | Payment amount |
| `split_amount` | Amount paid to the secondary merchant |
| `message` | Error message (if failed) |

#### 5.13.3 Save Card with First Split Payment

**Endpoint:** `POST https://epoint.az/api/1/split-card-registration-with-pay`

Combines card registration with a split payment.

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Primary merchant identifier |
| `language` | Yes | String | Language: `az`, `en`, `ru` |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `amount` | Yes | Number | Total payment amount |
| `split_user` | Yes | String | Secondary merchant ID |
| `split_amount` | Yes | Number | Amount for the secondary merchant |
| `currency` | Yes | String | Currency: `AZN` |
| `description` | No | String | Description. Max 1000 characters |
| `success_redirect_url` | No | String | Custom success redirect URL |
| `error_redirect_url` | No | String | Custom error redirect URL |

#### Response

Initial response includes `status`, `transaction`, `redirect_url`, and `card_id`.

#### Callback Data Fields

| Parameter | Description |
|-----------|-------------|
| `status` | `success` or `failed` |
| `code` | `000` = successful |
| `card_id` | Unique card token for future payments |
| `order_id` | Your order ID |
| `transaction` | Epoint transaction ID |
| `bank_transaction` | Bank transaction reference |
| `bank_response` | Bank response description |
| `operation_code` | `200` = card registration with first payment |
| `rrn` | Retrieval Reference Number |
| `card_mask` | Masked card: `123456******1234` |
| `card_name` | Cardholder name |
| `amount` | Payment amount |
| `split_amount` | Amount paid to the secondary merchant |
| `other_attr` | Additional parameters |

---

### 5.14 Apple Pay & Google Pay (Token Widget)

Epoint provides an embeddable widget for Apple Pay and Google Pay web payments.

**Endpoint:** `POST https://epoint.az/api/1/token/widget`

#### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `amount` | Yes | Number | Payment amount |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `description` | Yes | String | Description. Max 1000 characters |

#### Response

```json
{
  "status": "success",
  "widget_url": "https://epoint.az/api/1/token/widget/000001"
}
```

#### Integration

Embed the `widget_url` in an `<iframe>` on your payment page:

```html
<iframe src="WIDGET_URL" width="100%" height="60" frameborder="0"></iframe>
```

#### Listening for Payment Completion

Add a `message` event listener to receive payment results from the widget iframe:

```javascript
window.addEventListener('message', function(event) {
    // event.data contains: { status: 'success', payment: { ... } }
    console.log(event.data);
    
    if (event.data.status === 'success') {
        // Payment completed successfully
    }
});
```

---

### 5.15 Google Pay (Mobile Native)

For native mobile app integration:

1. Implement Google Pay following the [official Google Pay documentation](https://developers.google.com/pay/api)
2. Submit screenshots to Epoint showing:
   - Google Pay button placement in your app
   - Button appearance
3. After review, Epoint provides a **Merchant ID** for production use

---

### 5.16 Wallet Payments

Epoint supports digital wallet payments (M10, BirBank, and others). This is a two-step process: retrieve available wallets, then create a payment.

#### 5.16.1 Get Available Wallets

**Endpoint:** `POST https://epoint.az/api/1/wallet/status`

##### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |

##### Response

Returns a flat JSON object mapping wallet IDs to wallet names:

```json
{
  "wallet_001": "M10",
  "wallet_002": "BirBank"
}
```

#### 5.16.2 Create Wallet Payment

**Endpoint:** `POST https://epoint.az/api/1/wallet/payment`

##### Request Parameters (JSON payload)

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `wallet_id` | Yes | String | Selected wallet ID from the status response |
| `amount` | Yes | Number | Payment amount |
| `currency` | Yes | String | Currency: `AZN` |
| `order_id` | Yes | String | Unique order ID. Max 255 characters |
| `description` | No | String | Description. Max 1000 characters |
| `language` | Yes | String | Language: `az`, `en`, `ru` |

##### Response

The response structure depends on the wallet type. Generally includes `status`, `transaction`, and a redirect URL or deep link for the wallet app.

---

### 5.17 Invoices

Epoint provides a full invoice management API.

**Base URL:** `POST https://epoint.az/api/1/invoices/`

All invoice endpoints use the standard `data` + `signature` authentication.

#### 5.17.1 Create Invoice

**Endpoint:** `POST https://epoint.az/api/1/invoices/create`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `sum` | Yes | Number | Invoice amount |
| `display` | Yes | Number | Display invoice publicly: `1` or `0` |
| `save_as_template` | Yes | Number | Save as reusable template: `1` or `0` |
| `status_installment` | No | Number | Enable installment: `1` or `0` |
| `name` | No | String | Recipient name |
| `description` | No | String | Invoice description. Max 1000 characters |
| `phone` | No | String | Recipient phone |
| `email` | No | String | Recipient email |
| `inn` | No | String | TIN (Tax Identification Number) |
| `contract_number` | No | String | Contract number |
| `merchant_order_id` | No | String | Your internal order ID |
| `period_from` | Yes | Date | Invoice validity start date |
| `period_to` | Yes | Date | Invoice validity end date |

> Optional: attach images via `invoice_images[]` parameter (jpg, png, jpeg, svg, bmp).

#### 5.17.2 Update Invoice

**Endpoint:** `POST https://epoint.az/api/1/invoices/update`

Same parameters as Create, plus:

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `id` | Yes | Number | Invoice ID to update |

#### 5.17.3 View Invoice

**Endpoint:** `POST https://epoint.az/api/1/invoices/view`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `id` | Yes | Number | Invoice ID |

#### 5.17.4 List Invoices

**Endpoint:** `POST https://epoint.az/api/1/invoices/list`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `type` | No | String | Filter: `incoming`, `outgoing`, `static` |
| `order` | No | String | Sort: `ascending`, `descending` |

#### 5.17.5 Send Invoice via SMS

**Endpoint:** `POST https://epoint.az/api/1/invoices/send-sms`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `id` | Yes | Number | Invoice ID |
| `phone` | Yes | String | Recipient phone number |

#### 5.17.6 Send Invoice via Email

**Endpoint:** `POST https://epoint.az/api/1/invoices/send-email`

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `public_key` | Yes | String | Merchant identifier |
| `id` | Yes | Number | Invoice ID |
| `email` | Yes | String | Recipient email address |

---

### 5.18 Heartbeat

**Endpoint:** `GET https://epoint.az/api/heartbeat`

Check if the Epoint service is available. No authentication required.

#### Response

```json
{
  "status": "ok"
}
```

---

## 6. Payment Statuses

| Status | Description |
|--------|-------------|
| `new` | Payment is registered in the Epoint system, awaiting user action |
| `success` | Payment completed successfully |
| `returned` | Payment has been refunded |
| `error` | An error occurred during payment processing |
| `server_error` | Internal server error during status check |

---

## 7. Bank Response Codes

| Code | Description |
|------|-------------|
| 000 | Confirmed (successful) |
| 100 | Rejected (general, no comments) |
| 101 | Declined — card has expired |
| 102 | Rejected — suspected fraud |
| 103 | Rejected — cardholder should contact acquirer |
| 104 | Rejected — restricted card |
| 105 | Rejected — contact acquirer security |
| 106 | Rejected — PIN attempts exceeded |
| 107 | Declined — contact card issuer |
| 108 | Declined — refer to card issuer's special terms |
| 109 | Rejected — invalid merchant |
| 110 | Rejected — incorrect amount |
| 111 | Rejected — incorrect card number |
| 112 | Rejected — PIN required |
| 113 | Denied — inappropriate payment |
| 114 | Rejected — no account of requested type |
| 115 | Denied — requested function not supported |
| 116 | Declined — insufficient funds |
| 117 | Rejected — incorrect PIN |
| 118 | Rejected — no card data |
| 119 | Rejected — transaction not allowed by cardholder |
| 120 | Rejected — transaction not allowed to terminal |
| 121 | Declined — withdrawal limit exceeded |
| 122 | Rejected — security violation |
| 123 | Declined — frequency limit exceeded |
| 124 | Rejected — violation of the law |
| 125 | Rejected — card not valid |
| 126 | Rejected — invalid PIN block |
| 127 | Rejected — PIN length error |
| 128 | Rejected — PIN key synchronization failed |
| 129 | Rejected — suspected counterfeit card |
| 180 | Rejected — at the request of cardholder |
| 200 | Pick-up (general, no comments) |
| 201 | Pick-up — expired card |
| 202 | Pick-up — suspected fraud |
| 203 | Pick-up — contact acquirer |
| 204 | Pick-up — restricted card |

---

## 8. Code Examples

### PHP — Create Payment

```php
<?php

$public_key  = 'i000000001';
$private_key = 'your_private_key_here';

// 1. Build JSON payload
$payload = [
    'public_key'           => $public_key,
    'amount'               => '50.00',
    'currency'             => 'AZN',
    'language'             => 'az',
    'order_id'             => 'ORD-' . time(),
    'description'          => 'Payment for Order #123',
    'success_redirect_url' => 'https://yoursite.com/payment/success',
    'error_redirect_url'   => 'https://yoursite.com/payment/error',
];

// 2. Encode data
$data = base64_encode(json_encode($payload));

// 3. Generate signature
$signature = base64_encode(sha1($private_key . $data . $private_key, true));

// 4. Send request
$ch = curl_init('https://epoint.az/api/1/request');
curl_setopt_array($ch, [
    CURLOPT_POST           => true,
    CURLOPT_POSTFIELDS     => http_build_query(['data' => $data, 'signature' => $signature]),
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER     => ['Content-Type: application/x-www-form-urlencoded'],
]);

$response = json_decode(curl_exec($ch), true);
curl_close($ch);

if ($response['status'] === 'success') {
    // Redirect user to payment page
    header('Location: ' . $response['redirect_url']);
    exit;
} else {
    echo 'Error: ' . ($response['message'] ?? 'Unknown error');
}
```

### PHP — Verify Callback

```php
<?php

$private_key = 'your_private_key_here';

// Receive callback parameters
$data      = $_POST['data'];
$signature = $_POST['signature'];

// Verify signature
$expected_signature = base64_encode(sha1($private_key . $data . $private_key, true));

if ($expected_signature !== $signature) {
    http_response_code(403);
    die('Invalid signature');
}

// Decode payment result
$result = json_decode(base64_decode($data), true);

if ($result['status'] === 'success') {
    // Payment successful — fulfill the order
    $order_id    = $result['order_id'];
    $transaction = $result['transaction'];
    $amount      = $result['amount'];
    $rrn         = $result['rrn'];
    // ... update your database
} else {
    // Payment failed
    $order_id = $result['order_id'];
    $message  = $result['message'];
    // ... handle failure
}

http_response_code(200);
echo 'OK';
```

### Java — Create Payment

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Base64;
import java.util.LinkedHashMap;
import java.util.Map;

public class EpointPayment {

    private static final String BASE_URL = "https://epoint.az";
    private static final String REQUEST_PATH = "/api/1/request";

    public static String createPayment(String publicKey, String privateKey,
                                        String amount, String orderId,
                                        String description, String successUrl,
                                        String errorUrl) throws Exception {

        // 1. Build JSON payload
        Map<String, Object> payload = new LinkedHashMap<>();
        payload.put("public_key", publicKey);
        payload.put("amount", amount);
        payload.put("currency", "AZN");
        payload.put("language", "az");
        payload.put("order_id", orderId);
        payload.put("description", description);
        payload.put("success_redirect_url", successUrl);
        payload.put("error_redirect_url", errorUrl);

        // 2. Encode data
        String jsonString = new com.fasterxml.jackson.databind.ObjectMapper()
                .writeValueAsString(payload);
        String data = Base64.getEncoder()
                .encodeToString(jsonString.getBytes(StandardCharsets.UTF_8));

        // 3. Generate signature
        String signString = privateKey + data + privateKey;
        MessageDigest sha1 = MessageDigest.getInstance("SHA-1");
        byte[] hash = sha1.digest(signString.getBytes(StandardCharsets.UTF_8));
        String signature = Base64.getEncoder().encodeToString(hash);

        // 4. Send POST request (form-encoded: data=...&signature=...)
        // Use your preferred HTTP client (RestTemplate, HttpClient, OkHttp, etc.)
        // POST to: https://epoint.az/api/1/request
        // Content-Type: application/x-www-form-urlencoded
        // Body: data=<data>&signature=<signature>

        return data; // Replace with actual HTTP call
    }

    public static boolean verifySignature(String privateKey, String data,
                                           String receivedSignature) throws Exception {
        String signString = privateKey + data + privateKey;
        MessageDigest sha1 = MessageDigest.getInstance("SHA-1");
        byte[] hash = sha1.digest(signString.getBytes(StandardCharsets.UTF_8));
        String expectedSignature = Base64.getEncoder().encodeToString(hash);
        return expectedSignature.equals(receivedSignature);
    }
}
```

### JavaScript / Node.js — Create Payment

```javascript
const crypto = require('crypto');
const axios = require('axios');
const qs = require('querystring');

const PUBLIC_KEY = 'i000000001';
const PRIVATE_KEY = 'your_private_key_here';
const BASE_URL = 'https://epoint.az';

async function createPayment(amount, orderId, description, successUrl, errorUrl) {
    // 1. Build JSON payload
    const payload = {
        public_key: PUBLIC_KEY,
        amount: amount.toString(),
        currency: 'AZN',
        language: 'az',
        order_id: orderId,
        description: description,
        success_redirect_url: successUrl,
        error_redirect_url: errorUrl,
    };

    // 2. Encode data
    const data = Buffer.from(JSON.stringify(payload)).toString('base64');

    // 3. Generate signature (SHA-1 raw → base64)
    const signString = PRIVATE_KEY + data + PRIVATE_KEY;
    const hash = crypto.createHash('sha1').update(signString, 'utf8').digest();
    const signature = hash.toString('base64');

    // 4. Send request
    const response = await axios.post(
        `${BASE_URL}/api/1/request`,
        qs.stringify({ data, signature }),
        { headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    );

    return response.data;
    // { status: 'success', transaction: 'tw...', redirect_url: 'https://epoint.az/...' }
}

function verifyCallback(data, receivedSignature) {
    const signString = PRIVATE_KEY + data + PRIVATE_KEY;
    const hash = crypto.createHash('sha1').update(signString, 'utf8').digest();
    const expectedSignature = hash.toString('base64');
    return expectedSignature === receivedSignature;
}
```

### Python — Create Payment

```python
import json
import base64
import hashlib
import requests

PUBLIC_KEY = 'i000000001'
PRIVATE_KEY = 'your_private_key_here'
BASE_URL = 'https://epoint.az'


def create_payment(amount, order_id, description, success_url, error_url):
    # 1. Build JSON payload
    payload = {
        'public_key': PUBLIC_KEY,
        'amount': str(amount),
        'currency': 'AZN',
        'language': 'az',
        'order_id': order_id,
        'description': description,
        'success_redirect_url': success_url,
        'error_redirect_url': error_url,
    }

    # 2. Encode data
    json_string = json.dumps(payload)
    data = base64.b64encode(json_string.encode('utf-8')).decode('utf-8')

    # 3. Generate signature (SHA-1 raw bytes → base64)
    sign_string = PRIVATE_KEY + data + PRIVATE_KEY
    sha1_hash = hashlib.sha1(sign_string.encode('utf-8')).digest()
    signature = base64.b64encode(sha1_hash).decode('utf-8')

    # 4. Send request
    response = requests.post(
        f'{BASE_URL}/api/1/request',
        data={'data': data, 'signature': signature},
        headers={'Content-Type': 'application/x-www-form-urlencoded'},
    )

    return response.json()


def verify_callback(data: str, received_signature: str) -> bool:
    sign_string = PRIVATE_KEY + data + PRIVATE_KEY
    sha1_hash = hashlib.sha1(sign_string.encode('utf-8')).digest()
    expected_signature = base64.b64encode(sha1_hash).decode('utf-8')
    return expected_signature == received_signature
```

---

## Appendix: API Endpoint Summary

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/1/request` | POST | Create payment order (returns redirect URL) |
| `/api/1/checkout` | POST | Direct form redirect to payment page |
| `/api/1/get-status` | POST | Check payment status |
| `/api/1/refund` | POST | Refund a settled transaction (full or partial) |
| `/api/1/reverse` | POST | Cancel/void a transaction |
| `/api/1/card-registration` | POST | Save card (tokenize) |
| `/api/1/execute-pay` | POST | Pay with saved card |
| `/api/1/card-registration-with-pay` | POST | Save card + first payment |
| `/api/1/refund-request` | POST | Disburse funds to saved card |
| `/api/1/pre-auth-request` | POST | Pre-authorize (hold funds) |
| `/api/1/pre-auth-complete` | POST | Capture pre-authorized payment |
| `/api/1/split-request` | POST | Create split payment |
| `/api/1/split-execute-pay` | POST | Split payment with saved card |
| `/api/1/split-card-registration-with-pay` | POST | Save card + first split payment |
| `/api/1/token/widget` | POST | Get Apple Pay / Google Pay widget URL |
| `/api/1/wallet/status` | POST | List available wallets |
| `/api/1/wallet/payment` | POST | Create wallet payment |
| `/api/1/invoices/create` | POST | Create invoice |
| `/api/1/invoices/update` | POST | Update invoice |
| `/api/1/invoices/view` | POST | View invoice details |
| `/api/1/invoices/list` | POST | List all invoices |
| `/api/1/invoices/send-sms` | POST | Send invoice via SMS |
| `/api/1/invoices/send-email` | POST | Send invoice via email |
| `/api/heartbeat` | GET | Service health check |
