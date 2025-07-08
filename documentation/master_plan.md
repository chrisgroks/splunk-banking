# Simple Splunk to OpenTelemetry Demo Plan

## Project Overview
Build a simple demo showing messy Splunk monitoring → clean OpenTelemetry. **Agent builds this in ~10 minutes.**

## What to Build

### Simple Banking App
- **Backend:** Basic Node.js/Express with 3-4 routes
- **Frontend:** One page with a few buttons (login, transfer, balance, logout)
- **Database:** Just a JSON file or in-memory data
- **UI:** Clean, simple banking look

### Demo Flow
1. **Messy Splunk Phase:** Show overly complex logging
2. **Clean OpenTelemetry Phase:** Show simple, standardized telemetry
3. **Same Splunk Dashboard:** Display both approaches

## Phase 1: Messy Splunk Implementation

### What Makes It Messy
```javascript
// Multiple competing loggers
const logger1 = require('winston');
const logger2 = require('bunyan'); 
const customLogger = require('./custom-splunk-logger');

app.post('/transfer', (req, res) => {
  // Too many logs, different formats
  logger1.info(`TRANSFER START ${req.user.id} ${Date.now()}`);
  logger2.debug({msg: 'transfer_init', user: req.user.id, time: new Date()});
  customLogger.log('BANKING_TRANSFER_INITIATED', req.user, req.body);
  console.log(`[AUDIT] Transfer by ${req.user.id}`);
  
  // Overly complex correlation
  const correlationId = `${req.user.id}-${Date.now()}-${Math.random()}`;
  req.complexCorrelation = correlationId;
  
  // Too granular tracking
  logger1.time('validation_start');
  logger2.info('validating_request');
  customLogger.debug('REQUEST_VALIDATION_PHASE_1');
});
```

### Splunk Setup
- Configure HEC with provided token
- Send messy logs to Splunk Cloud
- Create basic dashboard showing the noise

## Phase 2: Clean OpenTelemetry

### Simple OTel Implementation
```javascript
// One simple logger
const { trace, metrics } = require('@opentelemetry/api');

app.post('/transfer', (req, res) => {
  // Clean, consistent logging
  const span = trace.getActiveSpan();
  span.setAttributes({
    'operation': 'transfer',
    'user.id': req.user.id
  });
  
  // Simple metrics
  transferCounter.add(1);
});
```

### OTel Collector Config
```yaml
# Simple config
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

exporters:
  splunk_hec:
    endpoint: "your-splunk-cloud-url"
    token: "${SPLUNK_HEC_TOKEN}"

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [splunk_hec]
```

## What Agent Builds

### 1. Banking App (5 minutes)
- Express server with 4 routes: `/login`, `/transfer`, `/balance`, `/logout`
- Simple HTML page with 4 buttons
- Basic authentication (hardcoded user)
- JSON file for account data

### 2. Messy Splunk Version (3 minutes)
- Install multiple logging libraries
- Add overly complex logging to each route
- Configure HEC to send to Splunk Cloud

### 3. Clean OTel Version (2 minutes)
- Add OpenTelemetry SDK
- Replace messy logging with clean OTel instrumentation
- Configure collector to send to same Splunk dashboard

## Files Created
```
banking-demo/
├── package.json
├── server.js (with both messy and clean versions)
├── public/index.html (simple banking UI)
├── data.json (account data)
├── otel-collector.yaml
└── README.md (how to run)
```

## Demo Script
1. **Show messy version:** Run app, click buttons, show noisy Splunk dashboard
2. **Show clean version:** Switch to OTel code, show clean dashboard
3. **Compare:** Same functionality, much cleaner telemetry

## Success Criteria
- App runs locally in under 1 minute
- Buttons trigger telemetry visible in Splunk
- Clear difference between messy and clean approaches
- Single dashboard shows both data types

This is it. No complex features, no weeks of work, just a simple demo that tells the story.