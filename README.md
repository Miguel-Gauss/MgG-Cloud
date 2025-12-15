#  VM Cloud Management Platform

Plateforme complète de gestion de machines virtuelles KVM avec interface web moderne.

##  Fonctionnalités

### Backend (Spring Boot)
- ✅ Déploiement automatique de VMs Ubuntu
- ✅ Gestion complète (start/stop/delete)
- ✅ Configuration cloud-init
- ✅ API REST JSON
- ✅ Monitoring des ressources

### Frontend (React + Vite)
- ✅ Interface utilisateur moderne
- ✅ Déploiement en 1 clic
- ✅ Monitoring temps réel
- ✅ Graphiques d'utilisation
- ✅ Design responsive

##  Architecture
VM-CLOUD-PROJECT/
├── backend/ # Spring Boot API
├── frontend/ # React Application
└── README.md

##  Installation

### Prérequis
- Java 17+
- Node.js 16+
- KVM/libvirt installé
- Ubuntu 22.04 image

### 1. Backend
```bash
cd backend
./mvnw spring-boot:run
# API disponible sur http://localhost:3001
cd frontend
npm install
npm run dev
# Application sur http://localhost:5173
# MgG-Cloud
