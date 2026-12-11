# Cartographie de la surface d'exposition – Fictia SAS (livrable 09)

Légende : rouge = critique, orange = élevée, pointillés = lien indirect ou hors périmètre.

```mermaid
flowchart LR
  D["fictia.example<br/>Fictia SAS · NS hebergeurx"]
  D --> www["www<br/>203.0.113.10<br/>nginx 1.24 · WordPress 6.2.2"]
  D --> mail["mail<br/>203.0.113.15<br/>Postfix · M365<br/>SPF ~all · DMARC p=none"]
  D --> vpn["vpn<br/>203.0.113.20<br/>FortiOS 7.0.12"]
  D --> nx["nexusops<br/>203.0.113.30<br/>nginx 1.24"]
  D --> api["api<br/>203.0.113.31<br/>Swagger /docs public"]
  D --> stg["staging-nexusops<br/>203.0.113.24<br/>Jenkins 2.346.3 :8080<br/>PostgreSQL 13 :5432"]
  D --> gr["grafana<br/>203.0.113.40<br/>Grafana 8.3.0 :3000"]
  D --> intra["intranet<br/>10.30.0.12 IP privée"]
  D --> shop["shop<br/>CNAME vers PaaS 404<br/>takeover possible"]
  D -.-> jo["jenkins-old<br/>198.51.100.77 réattribuée<br/>hors périmètre"]

  git[("Dépôt public<br/>fictia-nexusops-scripts<br/>.env : 2 secrets")] -->|"mot de passe BDD"| stg

  subgraph P["Personnes clés"]
    SB["DSI"]
    TL["Admin sys/réseaux<br/>photo + version VPN"]
    HM["Dev NexusOps<br/>auteur du dépôt"]
    MD["Communication<br/>PDF : mdurand, FS-PARIS01"]
    JP["RH"]
  end
  TL -.-> vpn
  HM -.-> git
  MD -.-> www

  classDef crit fill:#f8d7da,stroke:#c0392b,color:#000
  classDef haut fill:#fde2c8,stroke:#e67e22,color:#000
  class stg,gr,git crit
  class shop,vpn,mail haut
```