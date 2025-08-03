# PropVivo-Customer-Support-Voice-Portal

This repository contains the backend portion of a customer support system designed as a hiring assignment for PropVivo. The goal is to demonstrate real-time incoming call detection, customer lookup, and live voice modulation from Indian to American accent.

---

## ✅ Features Implemented

### 1. Incoming Call Detection

* Integrated with **Twilio Programmable Voice** via webhook.
* Incoming call events are received by `/api/calls/webhook`.
* Events are pushed to the front end in real-time using **SignalR**.

### 2. Automatic Customer Lookup

* When a call is received, the backend searches MongoDB for a customer record using the caller’s phone number.
* If found, the customer details are included in the SignalR broadcast.

### 3. Real-Time Voice Modulation (via Azure Speech SDK)

* Voice modulation is implemented using **Azure’s Speech Services**:

  * **Speech Recognition** (STT) using Indian English.
  * **Speech Synthesis** (TTS) using American-accented neural voice.
* `POST /api/voice/convert` accepts raw audio and returns modulated audio.

### 4. Error Handling

* All APIs are wrapped in a custom middleware to catch unhandled exceptions.
* If Azure or Twilio fails, the backend returns meaningful HTTP error codes and error messages.
* Front end can use fallback mechanisms (e.g., play original audio) based on response.

---

## 🧠 Why Azure Speech SDK?

* Speed of development
* High-quality American-accent neural voices
* Built-in language detection and transcription

### ⏱ Limitations

* 1–2s latency due to buffering + processing
* Not truly frame-level real-time (but good enough for a proof-of-concept)

---

## Why not a voice-conversion model?

While frame-level real-time modulation (e.g., with RVC or So-VITS) is ideal for production, it:

* Requires a GPU-backed server to run inference in under 100–200ms

* Needs significant setup (Docker, Python inference server, audio streaming)

* Cannot be tested locally without GPU acceleration, and since my system does not have a GPU, I was unable to validate or demonstrate that approach

## ⚠️ Since this was a hiring test assignment and required a fully working and verifiable submission, using a GPU-dependent model that I couldn’t test locally would have been irresponsible. Instead, I opted for Azure to demonstrate the concept end-to-end with a clear path for future upgrades to real-time voice conversion once proper infrastructure is available.

This implementation proves the concept using Azure reliably and professionally, and documents how the real-time architecture can be evolved later.

---

## 📦 Tech Stack

* **C# .NET 8 Web API**
* **MongoDB** (Atlas or local)
* **Azure Speech SDK**
* **Twilio Programmable Voice**
* **SignalR** for real-time messaging
* **Serilog** for logging

---

## 🛠 How to Run

### Prerequisites

* .NET 8 SDK
* MongoDB running locally or MongoDB Atlas URI
* Azure Speech Services key & region
* Twilio account with a phone number

---

## 📁 Structure

```
/Controllers
  CallWebHookController.cs
  VoiceController.cs
/Data
  MongoContext.cs
/Hubs
  CallHub.cs
/Middleware
  ExceptionHandlingMiddleware.cs
/Models
  Customer.cs, CallLog.cs, CallEvent.cs
/Services
  CustomerService.cs
  CallLogService.cs
  AzureVoiceModulationService.cs
  TwilioCallDetectionService.cs
```
---

## 🧑‍💼 Author

**Debojeet Bose**

---
