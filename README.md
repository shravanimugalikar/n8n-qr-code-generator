# n8n QR Code Generator

A simple QR Code Generator workflow built using n8n.

## Overview

This workflow accepts text or a URL through a webhook, generates a QR code image using the QRServer API, and returns the generated QR code to the user.

## Features

* Webhook-based API
* Dynamic QR code generation
* PNG image output
* Supports URLs and plain text
* No custom code required

## Workflow Architecture

Receive QR Request
↓
Generate QR Code Image
↓
Return QR Code

## Technologies Used

* n8n
* Docker
* QRServer API
* Webhooks
* HTTP Request Node

## Webhook Configuration

Method:

POST

Path:

generate-qr

Example Request

```bash
curl -X POST http://localhost:5678/webhook-test/generate-qr \
-H "Content-Type: application/json" \
-d "{\"text\":\"https://google.com\"}"
```

Example Input

```json
{
  "text": "https://google.com"
}
```

## Node Configuration

### Receive QR Request

* Type: Webhook
* Method: POST
* Path: generate-qr

### Generate QR Code Image

* Type: HTTP Request
* Method: GET
* Response Format: File

Expression:

```javascript
{{ "https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=" + encodeURIComponent($json.body.text) }}
```

### Return QR Code

* Type: Respond to Webhook
* Response Type: Binary File

## Sample Use Cases

* Website QR codes
* Event registrations
* Product links
* Contact sharing
* Text encoding

## Future Enhancements

* Custom QR sizes
* Custom colors
* Logo embedding
* Bulk QR generation
* Google Sheets integration


