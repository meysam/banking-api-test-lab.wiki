# 🏦 Fund Transfer (dummyBankApi + Rest-Assured)

**Goal:**
Write Rest-Assured tests that create two accounts, create a transfer transaction, verify it, update it, and clean up.

**API:** `http://localhost:3001`
**Endpoints:**

* `POST /api/accounts`
* `GET /api/accounts/{id}`
* `POST /api/transactions`
* `GET /api/transactions/{id}`
* `PUT /api/transactions/{id}`
* `DELETE /api/transactions/{id}`

**Test Data:**

* Account A: `{ "Id": 2001, "Code": "alice", "Name": "Alice Doe" }`
* Account B: `{ "Id": 2002, "Code": "bob", "Name": "Bob Roe" }`
* Transaction:

  ```
  {
    "Id": 90001,
    "Amount": 125.50,
    "Type": 2,
    "AccountCodeFrom": "alice",
    "AccountCodeTo": "bob",
    "Comment": "Rent part"
  }
  ```

**Tasks:**

1. Create Account A & B → expect 200/201 and matching body fields.
2. GET Account A → expect 200, `Code="alice"`, `Name="Alice Doe"`.
3. POST Transaction → expect 200/201, returned `Id=90001` and fields match.
4. GET Transaction → expect 200, verify `Amount`, `AccountCodeFrom/To`, `Comment`.
5. PUT Transaction (update `Comment` to `"Rent part (updated)"`) → expect 200 and updated field.
6. DELETE Transaction → expect 200/204. *(Optional: delete accounts.)*

**Acceptance Criteria (pass if all true):**

* All requests return expected HTTP status codes.
* Response JSON exactly matches created/updated fields.
* No unexpected 4xx/5xx.
* Tests are idempotent (can re-run after cleanup).

**Deliverables:**

* `DummyBankApiTransferTest.java` (JUnit 5) with Rest-Assured.
* `README.md` with how to run server (`npm install`, `npm run start`, `mongod`) and tests.

