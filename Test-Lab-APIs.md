# 🏦 Rest-Assured Banking Assignment

This assignment uses [dummyBankApi](https://github.com/nmpegetis/dummyBankApi) to practice API testing with Rest-Assured.

## 🎯 Goal
Write JUnit + Rest-Assured tests to:
1. Create two accounts
2. Verify accounts exist
3. Create a fund transfer transaction
4. Verify transaction details
5. Update transaction comment
6. Delete transaction (and optionally accounts)

## 🛠 Prerequisites
- Java 17+
- Maven 3+
- Node.js 14+
- MongoDB running locally

## 🚀 Setup API
```bash
# Clone and run dummyBankApi
git clone https://github.com/nmpegetis/dummyBankApi.git
cd dummyBankApi
npm install
npm start
