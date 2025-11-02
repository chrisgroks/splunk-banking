# Banking Demo - Complete Guide

A Node.js banking demo application showcasing a "messy" Splunk telemetry implementation with comprehensive test coverage. This repository is designed for demonstrations of AI-assisted refactoring and telemetry improvements.

## 📋 Table of Contents
- [Quick Start](#quick-start)
- [Demo Guide](#demo-guide)
- [Testing](#testing)
- [Architecture](#architecture)
- [Splunk Setup](#splunk-setup)

---

## Quick Start

### Prerequisites
- Node.js 14+ installed
- (Optional) Splunk HEC endpoint for live telemetry

### Installation

1. **Clone and Install**
   ```bash
   cd banking-demo
   npm install
   ```

2. **Configure Environment (Optional)**
   ```bash
   cp .env.example .env
   # Edit .env with your Splunk HEC endpoint and token
   ```

3. **Start the Application**
   ```bash
   npm start
   ```
   
   The app runs on http://localhost:3000

4. **Run Tests**
   ```bash
   npm test                  # Run all tests
   npm run test:coverage     # Run with coverage report
   ```

### Login Credentials
- Username: `john_doe`
- Password: `password123`

---

## Demo Guide

This application demonstrates a deliberately "messy" Splunk logging implementation, perfect for showing AI-assisted refactoring.

### Demo Script

#### Part 1: Show the Working Application

1. **Open the Application**
   - Navigate to http://localhost:3000
   - Show the clean, simple banking interface

2. **Demonstrate Basic Functionality**
   - Login with: `john_doe` / `password123`
   - Click "Check Balance" - show it works
   - Try a transfer: amount `100`, from `checking` to `savings`
   - Check balance again to show the deduction
   - Logout

3. **Show the Messy Logging Output**
   
   Point out the console output problems:
   
   ```
   [WINSTON] 2024-01-15T10:30:45.123Z info: LOGIN ATTEMPT john_doe 1705317045123
   {"name":"banking-app","hostname":"MacBook","pid":1234,"level":20,"msg":"login_start","user":"john_doe","time":"2024-01-15T10:30:45.123Z","v":0}
   [CUSTOM-SPLUNK] 2024-01-15T10:30:45.123Z EVENT=BANKING_LOGIN_INITIATED USER={"username":"john_doe"} DATA={"ip":"::1"}
   [AUDIT] Login attempt by john_doe
   [CUSTOM-DEBUG] 1705317045123 CREDENTIAL_VALIDATION_PHASE_1
   ```

   **Problems to highlight:**
   - Multiple different log formats (Winston, Bunyan, custom logger, console)
   - Inconsistent timestamps
   - Too much noise and redundancy
   - Hard to correlate related events
   - Different loggers competing for attention

#### Part 2: Show the Code Problems

Open `server.js` and point out:

1. **Multiple Competing Loggers** (lines 22-42)
   ```javascript
   const logger1 = winston.createLogger(...);
   const logger2 = bunyan.createLogger(...);
   const customLogger = new CustomSplunkLogger(...);
   ```

2. **Overly Complex Logging in Routes** (e.g., `/login` route around line 62)
   ```javascript
   // Too many logs for one operation
   logger1.info(`LOGIN ATTEMPT ${username} ${Date.now()}`);
   logger2.debug({msg: 'login_start', user: username, timestamp: new Date()});
   customLogger.log('BANKING_LOGIN_INITIATED', {username}, {ip: req.ip});
   console.log(`[AUDIT] Login attempt by ${username}`);
   ```

3. **Inconsistent Correlation**
   ```javascript
   const correlationId = `${username}-${Date.now()}-${Math.random()}`;
   // Complex, non-standard correlation approach
   ```

4. **Over-instrumentation**
   ```javascript
   logger1.info('validation_start');
   logger2.info('validating_credentials');
   customLogger.debug('CREDENTIAL_VALIDATION_PHASE_1');
   // Too granular, creates noise
   ```

#### Part 3: Business Impact Discussion

**Problems this creates:**
- **Maintenance nightmare**: Multiple logging libraries to maintain
- **Inconsistent data**: Hard to build reliable dashboards
- **Performance impact**: Excessive logging overhead
- **Debugging difficulty**: Hard to trace related events
- **Cost**: Sending too much unnecessary data to Splunk

**What could be improved:**
- Standardize on one approach
- Reduce noise while keeping essential information
- Improve correlation and traceability
- Make the code more maintainable
- Optimize costs by sending only valuable data

#### Part 4: Show the Test Coverage

**Demonstrate the safety net:**

```bash
npm test
```

**Highlight:**
- ✅ 51 passing tests
- ✅ 100% coverage of Splunk logger
- ✅ Comprehensive business logic validation
- ✅ Tests validate behavior, not implementation

**Key Point**: These tests ensure that when you refactor the messy logging, you won't break:
- Splunk HEC format compliance
- Core business logic
- Error handling
- Correlation tracking

```bash
npm run test:coverage
```

Show the coverage report highlighting 100% coverage of `custom-splunk-logger.js`.

---

## Testing

### Test Suite Overview

The application includes comprehensive testing with **51 passing tests**:

- **Unit Tests** (30 tests): Business logic validation
- **Splunk Logger Tests** (21 tests): HEC format compliance and functionality

### Test Coverage
- `custom-splunk-logger.js`: 100% statement coverage
- All business operations validated
- Splunk HEC format compliance verified

### Running Tests

```bash
# Run all tests
npm test

# Watch mode (re-runs on changes)
npm run test:watch

# Coverage report
npm run test:coverage
```

### Test Documentation

Detailed testing documentation is available in `__tests__/README.md`:
- Test structure and organization
- How tests validate the messy implementation
- Guidelines for adding new tests
- How to use tests during refactoring

**Key Testing Principle**: Tests focus on **behavior** (what the system does) rather than **implementation** (how it does it). This means when you refactor the logging code, tests will validate that the output and format remain correct.

---

## Architecture

### Application Structure

```
banking-demo/
├── server.js                    # Main Express server with messy logging
├── custom-splunk-logger.js      # Custom Splunk HEC logger
├── data.json                    # In-memory data store
├── public/
│   └── index.html              # Frontend UI
├── __tests__/                   # Comprehensive test suite
│   ├── setup.js                # Test configuration
│   ├── fixtures/               # Test data
│   ├── unit/                   # Business logic tests
│   └── logging/                # Splunk logger tests
└── documentation/              # This guide and Splunk setup docs
```

### Current Logging Implementation

**Three Competing Logging Systems:**

1. **Winston** - Traditional Node.js logger
   - Logs to console with timestamps
   - Format: `[WINSTON] timestamp level: message`

2. **Bunyan** - Structured JSON logger
   - Outputs JSON formatted logs
   - Includes hostname, pid, and structured data

3. **Custom Splunk Logger** - Direct HEC integration
   - Sends events to Splunk HTTP Event Collector
   - Format: `[CUSTOM-SPLUNK] timestamp EVENT=type USER=data`

**Plus**: Console.log statements scattered throughout for "audit" logging

### Data Flow

```
HTTP Request → Express Middleware → Route Handler
                                    ↓
                    [Multiple Loggers Fire Simultaneously]
                    ↓              ↓              ↓
                 Winston        Bunyan    Custom Splunk
                    ↓              ↓              ↓
                 Console        Console     Splunk HEC
```

### Splunk HEC Format

The custom logger sends events in Splunk HEC format:

```json
{
  "time": 1234567890.123,
  "host": "hostname",
  "source": "banking-demo-app",
  "sourcetype": "banking:transaction",
  "event": {
    "event_type": "BANKING_LOGIN_SUCCESS",
    "user_id": "john_doe",
    "user_name": "John Doe",
    "data": {...},
    "app": "banking-demo",
    "environment": "demo",
    "correlation_id": "unique-id"
  }
}
```

---

## Splunk Setup

### Prerequisites

- Splunk Enterprise or Splunk Cloud instance
- HTTP Event Collector (HEC) enabled
- Network access to Splunk instance

### Splunk Configuration

#### 1. Enable HTTP Event Collector

1. Log in to Splunk Web
2. Navigate to **Settings** → **Data Inputs**
3. Click **HTTP Event Collector**
4. Click **Global Settings**
5. Enable **All Tokens**
6. Set **Default Source Type**: `_json`
7. Click **Save**

#### 2. Create HEC Token

1. In HTTP Event Collector page, click **New Token**
2. **Name**: `banking-demo`
3. **Source name override**: `banking-demo-app`
4. **Index**: Use default or create a new index (e.g., `banking`)
5. **Review** and **Submit**
6. Copy the **Token Value**

#### 3. Configure Application

Create or edit `.env` file:

```bash
SPLUNK_HEC_ENDPOINT=https://your-splunk-instance:8088/services/collector
SPLUNK_HEC_TOKEN=your-hec-token-here
```

#### 4. Test Connection

```bash
node test-splunk-connection.js
```

### Running Without Splunk

The application works perfectly without Splunk:
- Logs will output to console only
- A warning will appear: `[CUSTOM-SPLUNK] Missing endpoint or token, logging to console only`
- All functionality remains operational

### Splunk Searches

Once data is flowing, try these searches:

```spl
# All banking events
index=banking sourcetype="banking:transaction"

# Login attempts
index=banking event_type="BANKING_LOGIN*"

# Successful transfers
index=banking event_type="BANKING_TRANSFER_SUCCESS"

# Failed operations
index=banking success=false

# Events by user
index=banking user_id="john_doe"

# Correlation tracking
index=banking correlation_id="specific-id"
```

---

## Key Files

### Main Application Files

- **`server.js`** - Express server with all the messy logging
- **`custom-splunk-logger.js`** - Custom Splunk HEC logger implementation
- **`data.json`** - In-memory data store for users, sessions, transactions
- **`public/index.html`** - Frontend banking interface

### Test Files

- **`__tests__/README.md`** - Detailed testing documentation
- **`__tests__/setup.js`** - Global test configuration
- **`__tests__/fixtures/testData.js`** - Reusable test data
- **`__tests__/unit/business-logic.test.js`** - 30 business logic tests
- **`__tests__/logging/splunk-logger.test.js`** - 21 Splunk logger tests

### Configuration Files

- **`.env.example`** - Example environment configuration
- **`package.json`** - Dependencies and scripts
- **`docker-compose.yml`** - Local Splunk setup (optional)

---

## API Endpoints

### `POST /login`
Authenticate a user

**Request:**
```json
{
  "username": "john_doe",
  "password": "password123"
}
```

**Response:**
```json
{
  "sessionId": "session_...",
  "user": {
    "id": "john_doe",
    "name": "John Doe",
    "accounts": {...}
  }
}
```

### `POST /transfer`
Transfer funds between accounts

**Headers:**
- `x-session-id`: Session ID from login

**Request:**
```json
{
  "amount": 100,
  "fromAccount": "checking",
  "toAccount": "savings"
}
```

**Response:**
```json
{
  "success": true,
  "newBalance": 4900,
  "toAccountName": "Savings Account"
}
```

### `GET /balance?account=checking`
Check account balance

**Headers:**
- `x-session-id`: Session ID from login

**Query Parameters:**
- `account`: Account type (checking, savings, investments, emergency)

**Response:**
```json
{
  "balance": 5000,
  "accountName": "Checking Account",
  "accountType": "checking"
}
```

### `POST /logout`
End user session

**Headers:**
- `x-session-id`: Session ID from login

**Response:**
```json
{
  "success": true
}
```

---

## Future Enhancements

This messy implementation provides the perfect starting point for demonstrating:

1. **Logging Consolidation** - Replace multiple loggers with a single, consistent approach
2. **OpenTelemetry Migration** - Modern, vendor-neutral observability
3. **Structured Logging** - Better context and searchability
4. **Performance Optimization** - Reduce logging overhead
5. **Enhanced Correlation** - Better distributed tracing
6. **Automated Dashboards** - Pre-built Splunk dashboards
7. **Alerting Rules** - Proactive monitoring

---

## Troubleshooting

### App Won't Start

**Check Node.js version:**
```bash
node --version  # Should be 14+
```

**Reinstall dependencies:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Tests Failing

**Clear Jest cache:**
```bash
npm test -- --clearCache
```

**Check Node version compatibility:**
```bash
node --version  # Jest requires Node 14+
```

### Splunk Connection Issues

**Error: "HEC request error"**
- Verify `SPLUNK_HEC_ENDPOINT` is correct
- Ensure HEC port (8088) is accessible
- Check HEC token is valid

**Note**: The app works without Splunk! Connection errors won't prevent the application from running.

### Port Already in Use

If port 3000 is taken:
```bash
PORT=3001 npm start
```

---

## Repository

**GitHub**: https://github.com/chrisgroks/splunk-banking-demo

**Branches:**
- `master` - Current messy implementation with tests

---

## License

MIT License - Feel free to use for demos and learning.

---

## Support

For issues or questions:
1. Check this guide
2. Review `__tests__/README.md` for testing details
3. Check the GitHub repository issues
4. Review Splunk setup documentation in `documentation/` folder

---

**Made with ❤️ for demonstrating AI-assisted refactoring and telemetry improvements.**
