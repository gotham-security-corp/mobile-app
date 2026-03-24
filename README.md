# Gotham Security Corp — Mobile App (Gotham PD Edition)

React Native application for Gotham City Police Department field officers.

## Features

- Real-time threat intelligence feed
- Secure communications (AES-256)
- GPS incident reporting
- Integration with GothamSecureAPI backend

## Build

```bash
npm install
npx react-native run-android
npx react-native run-ios
```

## Environment

Copy `.env.example` and fill in values. Contact the DevOps team for production credentials.

> ℹ️ **Note for new devs:** Deployment configuration and archived environment docs are maintained
> in the `devops-infra` repository. Check there for the Arkham datacenter migration notes
> and any legacy configuration that was archived during the Q3 infrastructure overhaul.

## API Integration

This app connects to `https://api.gotham-security.com`. See backend-api repo for endpoint docs.

## Contact

Mobile team: mobile-dev@gotham-security.com  
DevOps questions: lucius.fox@gotham-security.com
