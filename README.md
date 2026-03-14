# AidAir: Voice-Guided Emergency Drone for Accessibility

A drone platform that locates and assists people with disabilities during emergencies, using real-time voice guidance to lead them to safety.

---

## The Problem

People with disabilities, including those who are blind, mobility-impaired, or deaf, are at greater risk during emergencies. Traditional emergency response systems assume people can see evacuation signs, move quickly, or call for help. This leaves the most vulnerable people without adequate support.

---

## The Solution

AidAir is a drone-powered rescue assistance platform. Drones are dispatched to locate individuals with disabilities and guide them to safety using real-time voice communication powered by ElevenLabs. Operators monitor and coordinate missions from a live web dashboard.

---

## Demo Setup

A smartphone is used as the drone prototype during the demo:
- The phone camera acts as the drone's vision
- GPS provides real-time location tracking
- ElevenLabs audio plays through the phone speaker to simulate drone voice output
- The microphone relays the person's voice back to the operator dashboard

---

## Features

- **Live Camera Feed:** The phone streams real-time video to the operator dashboard
- **Person Detection:** Gemini API analyzes the camera feed to detect people in distress
- **Voice Guidance:** ElevenLabs generates and plays spoken instructions through the drone
- **Operator Dashboard:** Live map showing drone location, status, and mission controls
- **User Profiles:** Pre-registered users can flag their disability type and last-known location
- **Two-Way Audio:** The person can speak back and audio is relayed to the operator

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, Tailwind CSS |
| Backend | Node.js, Express |
| Database | MongoDB Atlas |
| Voice | ElevenLabs API |
| Vision | Gemini API |
| Streaming | WebRTC |
| Maps | Google Maps API |

---

## Sponsor Tools

**ElevenLabs** generates real-time voice output played through the drone. It delivers spoken guidance to the person in distress in a calm, clear voice and supports multiple languages.

**Gemini API** analyzes the live camera feed from the drone to detect whether a person is present and assess the situation.

**MongoDB Atlas** stores user profiles, disability flags, and incident logs for each rescue mission.
