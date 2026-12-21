# Matrix Server Setup Wiki - Overview

## Welcome to the Matrix Server Setup Wiki

This documentation provides comprehensive guides for setting up a self-hosted Matrix server using Docker Compose.

## About This Project

This repository provides a self-hosted Matrix stack built with Docker Compose including:
- Synapse (Matrix homeserver)
- PostgreSQL database  
- Element Web client
- Optional components: Coturn, Ketesa, Nginx Proxy Manager, Matrix bridges

## Quick Start

```bash
chmod +x setup.sh
./setup.sh
```

The guided installer will:
1. Ask for installation directory below `/opt/`
2. Prompt for domain name and server IP  
3. Configure optional components (Coturn, NPM)
4. Set up Matrix bridges with API credentials
5. Generate all necessary configuration files
6. Start Docker Compose services

## Wiki Sections

### Installation Guide
Complete installation process with step-by-step instructions

### Configuration Guide  
Environment variables and .env file setup

### System Requirements
Hardware specifications and software dependencies

### Security Best Practices
Network security, SSL/TLS, authentication and container security

### Maintenance Operations
Service management, updates, user management and backups

### Matrix Bridges
Overview of supported bridges

### Troubleshooting Guide
Common issues and solutions

## Key Features

- Core Components: Synapse, PostgreSQL, Element Web
- Optional Components: Coturn (STUN/TURN), Nginx Proxy Manager, Matrix bridges  
- Guided Installation: Easy setup with interactive prompts
- Bridge Support: Telegram, WhatsApp, Signal, Slack, IRC bridges
- Security Features: Automatic SSL, encryption support

## Support

For complete documentation, please see the [Wiki](https://github.com/Fricofresh/matrix-server-setup/wiki) or check the `docs/` directory in this repository.