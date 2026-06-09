# RESTful Booker API Automation

## Overview

Automated end-to-end API testing using Postman and Newman.

### Test Coverage

- Generate Token
- Create Booking
- Get Booking
- Update Booking
- Delete Booking

### Tools

- Postman
- Newman
- JavaScript
- Git
- GitHub

### Run Command

```bash
newman run collections/RestfulBooker_Collection.json -e environments/QA_Environment.json
```